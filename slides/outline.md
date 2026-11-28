# Dàn slide → lấy số từ file nào

> Làm ở guide bước 5.1. Luật: **không có bằng chứng thì không có slide** — mỗi trang ≥1 con số / trích dẫn có nguồn / kết quả đo.
> Xuất PDF thành `demo-slides.pdf` ở thư mục gốc repo, nộp tại CP4 14:30 Thứ Bảy 28/11. Nộp PDF, không nộp link.

| # | Trang | Có gì | Số lấy từ | Xong |
|---|---|---|---|---|
| 1 | Người dùng & pain | Ai · việc gì · chỗ đau + số và trích dẫn | `evidence/summary.md` | ☑ |
| 2 | Vì sao chọn bài này | Bảng impact rút gọn + hướng bị loại | `spec.md` §2 | ☑ |
| 3 | Giải pháp | Lát cắt một câu · luồng 7 công cụ & guardrail 3 lớp · AI tự làm đến đâu, vì sao | `spec.md` §4 | ☑ |

> **Ghi chú bảo vệ kiến trúc (Slide 3 — nếu được hỏi về tầng hội thoại demo `/api/v1/converse`):** Đây chỉ là **1 lớp hội thoại LLM (`claude-haiku-5-5`) đặt trước workflow cố định**, toàn bộ quyết định chuyển luồng (`handoff`) do **code** thực hiện bằng `parse_request`, **không có vòng lặp multi-agent**, và **nằm hoàn toàn ngoài luồng chấm điểm `eval/` (`answer(text)`)**.

| 4 | Demo live | 1 trường hợp thường + 1 trường hợp khó (lấy từ bộ câu thử); mạng hỏng → video dự phòng | `eval/benchmark.csv` | ☑ |
| 5 | **Đánh giá thế nào** | Dataset · bộ câu thử · metric · lượt 1 → lượt 2 (+ lượt 3 OSM) so với chuẩn "đạt" (kèm run ID) · lỗi chính | `eval/README.md`, `eval/report.md` | ☑ |
| 6 | **Chi phí khi dùng thật** | Chi phí / task thành công · 3 kịch bản · so với impact | `cost/cost-estimate.md` | ☑ |
| 7 | Kết luận | Go / iterate / stop — dẫn số ở trang 1, 5, 6 | — | ☑ |
| 8 | Nếu có thêm 1 tuần | 2–3 việc, trỏ về lỗi còn lại / phản hồi người dùng | `eval/report.md` mục 4 · `validation/log.md` | ☑ |

**Trước khi lên:** tải repo về một máy khác (hoặc thư mục mới), chạy theo mục "Chạy trong 3 phút" của `README.md` · `.env` có trên máy demo, đã gọi thử 1 câu trong vòng 1 giờ trước giờ demo · video dự phòng mở được bằng cửa sổ ẩn danh · biết bản chạy thử sẽ làm gì với **1 câu thử lạ** của giám khảo.

Ai nói trang nào (mỗi người ≥1 phần):

| Trang | Người nói | Nội dung phụ trách |
|---|---|---|
| Trang 0 (Bìa) · Trang 3 (Giải pháp) · Trang 7 (Kết luận) | Bùi Đặng Nhật Nguyên | Giới thiệu ChargePilot, kiến trúc 7 công cụ + `/api/v1/converse` + HITL, chốt Go / Iterate |
| Trang 1 (Người dùng & pain) · Trang 2 (Vì sao chọn bài này) | Nguyễn Hoàng Gia An | Số liệu khảo sát `N=44 (n=41)`, trích dẫn `R05/R08/R29`, Impact `~136.344 phút/tháng`, hướng bị loại |
| Trang 4 (Demo live) · Trang 6 (Chi phí khi dùng thật) | Từ Huy Bảo | Ca `B01` & `B07` trên app mobile + video dự phòng, mô phỏng 50 phiên & bảng chi phí Haiku vs Sonnet |
| Trang 5 (Đánh giá thế nào) · Trang 8 (Nếu có thêm 1 tuần) | Trần Gia Bảo | Bộ 29 câu, 4 metric, Lượt 1 → Lượt 2 → Lượt 3, kế hoạch V-Green live & `validation/log.md` |
