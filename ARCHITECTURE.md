# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

**Domain:** Hỏi đáp Quy chế học vụ & Đời sống sinh viên (đăng ký tín chỉ, điểm số, cảnh báo học vụ, bảo lưu, tốt nghiệp, học phí, học bổng, ký túc xá, thư viện, thủ tục sinh viên).
**Người dùng mục tiêu:** Sinh viên cần tra cứu nhanh quy chế và thủ tục hành chính bằng giọng nói.
**Phạm vi:** 18 mục trong `knowledge/faq.md`. Câu hỏi ngoài phạm vi (thời tiết, giá cả, kiến thức chung...) được từ chối lịch sự và gợi ý hỏi chủ đề khác.

```text
Mic ─► WebRTC ─► Silero VAD ─► STT ─► LLM ◄──► search_knowledge (knowledge/faq.md)
                                       │
Loa ◄── WebRTC ◄────────────── TTS ◄───┘
                                       │
                                       └─► logs/transcript-<session>.jsonl
```

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | Deepgram `nova-3` | `AGENT_LANGUAGE=vi` | TODO: ghi nhận kết quả thực tế khi chạy với tiếng Việt |
| LLM | DeepSeek `deepseek-chat` (qua `LLM_BASE_URL`) | `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=300` | TODO: ghi nhận tốc độ & độ bám tài liệu sau khi tuning |
| TTS | Cartesia | `TTS_VOICE=<UUID>`, `TTS_SPEED=1.0` | TODO: ghi nhận chất lượng giọng tiếng Việt sau khi thử nghiệm |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | TODO: chốt giá trị tối ưu sau thí nghiệm mục 4 |
| Knowledge base | `knowledge/faq.md` (18 mục, quy chế học vụ & đời sống sinh viên) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tìm kiếm unigram + bigram tiếng Việt có IDF, đạt chuẩn eval offline |

## 3. Grounding và an toàn

- **System prompt (`src/voice_agent/prompts.py`):** Bắt buộc trả lời bằng tiếng Việt, không dùng markdown/emoji/bảng/gạch đầu dòng, giới hạn tối đa 3 câu ngắn phù hợp cho TTS.
- **Gọi tool:** Mọi câu hỏi kiến thức đều phải gọi `search_knowledge(query)` trước khi trả lời và chỉ dùng thông tin trong `results`. Các câu chào hỏi, cảm ơn, tạm biệt được trả lời tự nhiên không cần gọi tool.
- **Xử lý `found=false`:** Khi `KnowledgeBase.search` trả về rỗng (điểm < `KB_MIN_SCORE`), tool trả về `{"found": false, "results": []}`, prompt ép LLM trả lời `"Xin lỗi, mình chưa có thông tin này trong tài liệu."` và gợi ý chủ đề khác, tránh bịa thông tin.
- **An toàn log:** `TranscriptLogger` (`src/voice_agent/transcript.py`) chỉ ghi `ts`, `session`, `role`, `text` và cờ (`interrupted`/`greeting`) ra `logs/transcript-*.jsonl`; không ghi audio và không ghi API key.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`) | TODO | TODO | TODO | TODO |
| 1 | TODO | TODO | TODO | TODO | TODO |
| 2 | TODO | TODO | TODO | TODO | TODO |
| 3 | TODO | TODO | TODO | TODO | TODO |

Kết luận cấu hình chốt và trade-off: TODO

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Đã kiểm tra offline với 4 câu `expect: null` trong `eval/questions.json`; TODO: kiểm tra bằng giọng nói |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn để làm rõ | TODO: kiểm tra khi chạy `voice-agent run` |
| Người dùng ngắt lời | Dừng phát TTS ngay và lắng nghe câu mới (`ALLOW_INTERRUPTIONS=true`, dùng tai nghe) | TODO: kiểm tra và quay trong video demo |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo rõ HTTP 401/403/429 trước khi chạy | TODO: kiểm tra với API key |
| Người dùng im lặng lâu | Bot giữ kết nối và chờ lượt nói tiếp theo | TODO: kiểm tra thực tế |

## 6. Reproducibility

- Python 3.12 · `pipecat-ai[openai,anthropic,deepgram,cartesia,runner,silero,webrtc]>=1.18,<2` · Windows PowerShell
- Lệnh kiểm tra offline: `ruff check .`, `pytest -q`, `voice-agent eval`
- Lệnh chạy voice agent: `voice-agent run` (mở `http://localhost:7860/client`)
- TODO: ghi bổ sung phiên bản `pipecat-ai` cụ thể, model chốt, và điều kiện mạng khi đo latency thực tế.
