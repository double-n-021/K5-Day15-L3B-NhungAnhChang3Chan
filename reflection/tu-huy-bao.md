# Reflection — Từ Huy Bảo

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Mình trực tiếp viết lõi workflow cố định & kết nối model (`codebase/tools.py`, `codebase/agent.py`, `codebase/ai.py`), chốt hợp đồng API `v1.0.0` (`docs/API_CONTRACT.md`, `codebase/api_server.py`) và bổ sung tầng hội thoại front-door `/api/v1/converse` (`codebase/front_door.py`) để nhớ ngữ cảnh qua nhiều lượt chat trên mobile. Song song đó, mình tổng hợp số liệu khảo sát (`evidence/summary.md`), đồng bộ dữ liệu trạm/thời tiết, chạy & hoàn thiện báo cáo đánh giá (`eval/run-1..3`, `eval/report.md`), mô phỏng chi phí 50 phiên (`cost/cost-estimate.md`) và tinh chỉnh UX màn hình chính/tương tác AI trên `mobile/`.

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải tự sửa lại output AI):**
   Mình dùng trợ lý coding AI (Claude / Antigravity / Codex) để hỗ trợ dựng bộ câu thử lưới 4 chiều, viết khung API server, tối ưu giao diện thẻ đề xuất trạm trên mobile và viết script kiểm 3 metric code cho lượt đánh giá 3. Tuy nhiên, mình phải tự viết và rà kỹ toàn bộ công thức tính tầm an toàn, quy tắc né cao điểm/cứu pin `<15%`, siết hậu kiểm `check_answer` sau lỗi văn phong ở lượt 1 (`B20`, `B25`), giới hạn không để `/converse` lấn sang làm multi-agent, cũng như kiểm lại từng con số quy đổi USD/VND trong `cost/cost-estimate.md` và test thực tế luồng pin trên điện thoại.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   Ở lượt 1 (`run-1@20261127-193233`), câu `B13` (*"Pin 30%, VF e34, đang ở Phố Cổ. Tối nay đi chơi tiếp."*) trượt do kết nối API bị ngắt bất ngờ (`WinError 10054`) khi chưa có retry, còn ở lượt 3 (`run-3@20261128-134206`), câu `B07` và `B09` lệch kỳ vọng hạng 1 khi đồng bộ thêm 159 trạm OSM mới. Mình rút ra bài học rõ ràng: mọi luồng gọi LLM thực tế bắt buộc phải có retry và cơ chế giữ bản nháp an toàn do code sinh ra; đồng thời khi thay đổi dữ liệu nền thì cần chạy lại eval ngay và đối chiếu trung thực với chuẩn đã khóa từ CP2.
