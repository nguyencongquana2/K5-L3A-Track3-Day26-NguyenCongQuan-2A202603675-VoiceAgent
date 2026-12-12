# Đánh giá end-to-end

Đánh giá dựa trên bộ `eval/questions.json` (20 câu) và các phiên chạy giọng nói thật (`logs/transcript-81a11b04.jsonl`, `logs/transcript-7aef3f92.jsonl`, `logs/transcript-c8eac1ac.jsonl`) với cấu hình Deepgram `nova-3` + DeepSeek `deepseek-chat` + Cartesia TTS.

## 1. Retrieval offline

Kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 100% (20/20)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Một kỳ được đăng ký tối đa bao nhiêu tín chỉ? | Một kỳ được đăng ký tối đa bao nhiêu chính chỉ | Tối đa 24 tín chỉ; GPA ≥ 3.2 xin vượt khung 28 tín chỉ (`c8eac1ac`) | Đúng | Phiên `81a11b04` cũng trả lời đúng dù STT nghe `"tính chỉ"` |
| 2 | Giá vé máy bay đi Đà Nẵng tuần sau là bao nhiêu? | Giá vé máy bay đi Đà Nẵng tuần sau là bao nhiêu? | Xin lỗi, mình chưa có thông tin này trong tài liệu... (`c8eac1ac`) | Từ chối đúng | Ngoài phạm vi; gợi ý hỏi quy chế/học phí/thủ tục |
| 3 | Điều kiện xét tốt nghiệp và chuẩn đầu ra ngoại ngữ là gì? | Điều kiện xét tốt nghiệp và chuẩn đầu ra ngoài ngữ là gì? | Hoàn thành học phần, không điểm F, GPA ≥ 2.0, IELTS 5.5/B2, GDQP & GDTC (`c8eac1ac`) | Đúng | `search_knowledge` score `1.0` |
| 4 | Điều kiện làm khóa luận tốt nghiệp là gì? | Điều kiện làm / luận tốt nghiệp là gì? (`81a11b04`) | Lỗi `Connection error` tới `api.deepseek.com` | Lỗi mạng + cắt câu | `VAD_STOP_SECS=0.2` cắt câu làm 2 lượt |
| 5 | Giá vé máy bay đi Đà Nẵng tuần sau? (thử lại) | Giảo vé máy bay đi ra nắng tầm sau là bao nhiêu? (`81a11b04`) | Lỗi `Connection error` tới `api.deepseek.com` | Lỗi STT + mạng | Deepgram nghe nhầm nhiều từ |

*(Các câu còn lại trong `eval/questions.json` đã đạt 20/20 ở bước retrieval offline `voice-agent eval`, chưa chạy giọng nói hết do kết nối mạng tới `api.deepseek.com` chập chờn `WinError 10054`).*

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi đã nói) | 2 / 3 lượt hoàn chỉnh (`c8eac1ac`, `81a11b04`) |
| Từ chối đúng (ngoài phạm vi đã nói) | 1 / 1 lượt hoàn chỉnh (`c8eac1ac`) |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai nhẹ / nặng) | 3/5 lượt có sai từ nhẹ (`chính chỉ`, `ngoài ngữ`), 1 lượt sai nặng (`ra nắng tầm sau`) |
| Latency trung bình (s) | ~1.19s (tính từ tổng TTFB + `VAD_STOP_SECS=0.2s` ở 3 lượt phiên `c8eac1ac`: 1.27s, 1.03s, 1.27s) |

## 4. Phân tích lỗi

1. **Ngắt câu quá sớm do `VAD_STOP_SECS=0.2`:** Ở phiên `81a11b04`, khi người dùng ngập ngừng nhẹ, VAD cắt câu thành 2–3 lượt riêng lẻ (`"Điều kiện làm"` / `"luận tốt nghiệp là gì?"`), làm LLM nhận ngữ cảnh không đầy đủ. Đề xuất: tăng `VAD_STOP_SECS` lên `0.6–0.8s`.
2. **Lỗi nhận dạng tiếng Việt của Deepgram `nova-3`:** Một số từ chuyên ngành/tên riêng bị nhận nhầm (`"tín chỉ"` → `"chính chỉ"` / `"tính chỉ"`, `"ngoại ngữ"` → `"ngoài ngữ"`, `"Đà Nẵng"` → `"ra nắng"`). Nhờ bộ `normalize` bỏ dấu và so khớp n-gram trong `knowledge.py`, retrieval vẫn tìm đúng mục (`score=0.46` và `1.0`).
3. **Lỗi kết nối tới `api.deepseek.com` (`WinError 10054`):** Một số lượt ở phiên `81a11b04` và `7aef3f92` bị đóng kết nối TLS từ phía mạng/host khi gọi LLM. Đề xuất: dùng mạng ổn định hơn hoặc chuyển `LLM_BASE_URL` sang endpoint ổn định hơn như Groq/OpenAI.
