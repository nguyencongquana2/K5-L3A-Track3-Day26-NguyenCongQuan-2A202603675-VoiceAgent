# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

**Domain:** Hỏi đáp Quy chế học vụ & Đời sống sinh viên (đăng ký tín chỉ, điểm số, cảnh báo học vụ, bảo lưu, tốt nghiệp, học phí, học bổng, ký túc xá, thư viện, thủ tục sinh viên).
**Người dùng mục tiêu:** Sinh viên cần tra cứu nhanh quy chế và thủ tục hành chính bằng giọng nói.
**Phạm vi:** 18 mục trong `knowledge/faq.md`. Câu hỏi ngoài phạm vi (thời tiết, giá cả, kiến thức chung...) được từ chối lịch sự và gợi ý hỏi chủ đề khác.

```text
Mic ─► WebRTC ─► Silero VAD ─► Deepgram STT ─► DeepSeek LLM ◄──► search_knowledge (knowledge/faq.md)
                                                     │
Loa ◄── WebRTC ◄────────────── Cartesia TTS ◄────────┘
                                                     │
                                                     └─► logs/transcript-<session>.jsonl
```

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | Deepgram `nova-3` | `AGENT_LANGUAGE=vi` | Streaming TTFB ~0.43–0.57s trong log thực tế; có $200 free credit |
| LLM | DeepSeek `deepseek-chat` (qua `LLM_BASE_URL`) | `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=300` | Hỗ trợ function calling, TTFB ~0.16–0.25s khi mạng ổn định |
| TTS | Cartesia | `TTS_VOICE=db6b0ed5-d5d3-463d-ae85-518a07d3c2b4`, `TTS_SPEED=1.0` | TTFB rất nhanh (~0.18–0.20s khi đã kết nối websocket), gói Free 20k credits/tháng |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Mặc định Pipecat 0.2s phản hồi nhanh nhưng dễ cắt câu khi ngập ngừng |
| Knowledge base | `knowledge/faq.md` (18 mục, quy chế học vụ & đời sống sinh viên) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tìm kiếm unigram + bigram tiếng Việt có IDF, đạt 100% (20/20) eval offline |

## 3. Grounding và an toàn

- **System prompt (`src/voice_agent/prompts.py`):** Bắt buộc trả lời bằng tiếng Việt, không dùng markdown/emoji/bảng/gạch đầu dòng, giới hạn tối đa 3 câu ngắn phù hợp cho TTS.
- **Gọi tool:** Mọi câu hỏi kiến thức đều phải gọi `search_knowledge(query)` trước khi trả lời và chỉ dùng thông tin trong `results`. Các câu chào hỏi, cảm ơn, tạm biệt được trả lời tự nhiên không cần gọi tool.
- **Xử lý `found=false`:** Khi `KnowledgeBase.search` trả về rỗng (điểm < `KB_MIN_SCORE`), tool trả về `{"found": false, "results": []}`, prompt ép LLM trả lời `"Xin lỗi, mình chưa có thông tin này trong tài liệu."` và gợi ý chủ đề khác, tránh bịa thông tin.
- **An toàn log:** `TranscriptLogger` (`src/voice_agent/transcript.py`) chỉ ghi `ts`, `session`, `role`, `text` và cờ (`interrupted`/`greeting`) ra `logs/transcript-*.jsonl`; không ghi audio và không ghi API key.

## 4. Thí nghiệm tuning

Số liệu đo thực tế từ log `TTFB` (cộng `VAD_STOP_SECS=0.2s`) trên các phiên chạy thật với cấu hình Deepgram + DeepSeek + Cartesia:

| # | Phiên / Cấu hình | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 1 | `81a11b04` (`VAD_STOP_SECS=0.2`, `temp=0.3`, `max_tokens=300`) | 1.94 | 2 (cắt câu làm 2–3 mảnh) | 1/3 (2 lượt sau lỗi mạng DeepSeek) | Lượt 1 trả lời đúng; 0.2s cắt câu khi người nói ngập ngừng |
| 2 | `7aef3f92` (`VAD_STOP_SECS=0.2`, `temp=0.3`, `max_tokens=300`) | — | 0 | 0/2 (lỗi `Connection error`) | Deepgram STT vẫn nghe được, nhưng DeepSeek bị `WinError 10054` |
| 3 | `c8eac1ac` (`VAD_STOP_SECS=0.2`, `temp=0.3`, `max_tokens=300`) | 1.19 | 0 | 3/3 (2 trong phạm vi + 1 từ chối) | Cả 3 lượt chạy mượt: STT 0.43–0.54s, LLM 0.16–0.25s, TTS 0.18–0.20s |

**Kết luận:** Với cấu hình hiện tại, khi mạng ổn định như phiên `c8eac1ac`, tổng độ trễ trung bình chỉ ~1.19s và trả lời/từ chối chính xác. Trade-off chính là `VAD_STOP_SECS=0.2` cho độ trễ thấp nhất nhưng dễ cắt câu khi người nói ngắt quãng (như ở phiên `81a11b04`); trong thực tế nên nâng lên `0.6–0.8s` nếu người dùng nói chậm hoặc ngập ngừng.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Đã kiểm tra: 4/4 câu `null` offline + 1/1 lượt giọng nói ở phiên `c8eac1ac` |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn; retrieval bỏ dấu vẫn chịu lỗi nhẹ | Đã kiểm tra: `"chính chỉ"` / `"ngoài ngữ"` vẫn tìm đúng mục |
| Người dùng ngắt lời | Dừng phát TTS ngay và lắng nghe câu mới (`ALLOW_INTERRUPTIONS=true`) | Đã kiểm tra: event `botInterrupted` ghi nhận ở phiên `81a11b04` |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo trước khi chạy; runtime ghi `ErrorFrame` không crash server | Đã kiểm tra: lỗi `WinError 10054` được log rõ và phiên tiếp theo vẫn chạy được |
| Người dùng im lặng lâu | Bot giữ kết nối và chờ lượt nói tiếp theo | Đã kiểm tra thực tế giữa các lượt |

## 6. Reproducibility

- **Môi trường:** Python 3.12.10 · `pipecat-ai` 1.18.0 · Windows 11 (`C:\venvs\day26` để tránh giới hạn đường dẫn 260 ký tự của `deepgram-sdk`)
- **Model:** Deepgram `nova-3` (STT) · DeepSeek `deepseek-chat` (LLM) · Cartesia (TTS) · Silero VAD
- **Lệnh kiểm tra & chạy:** `ruff check .`, `pytest -q`, `voice-agent eval`, `voice-agent run` (`http://localhost:7860/client`)
