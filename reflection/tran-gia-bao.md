# Reflection — Trần Gia Bảo

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Mình phụ trách khởi tạo nền tảng ứng dụng di động **ChargePilot AI** ngay từ giai đoạn dựng giao diện ban đầu (`mobile/`), bao gồm khung bản đồ 3D khu vực Hà Nội, giao diện trợ lý tương tác bằng giọng nói/văn bản và phần thông số trực quan cho 2 dòng xe mục tiêu (`VF e34` và `Evo200`). Sau giai đoạn hoàn thiện lõi và chạy đánh giá lượt 3 trên hệ thống mới, mình trực tiếp tham gia kiểm tra chéo độc lập `5` câu đại diện (`B08`, `B13`, `B15`, `B16`, `B17`) để xác nhận độ chính xác của cột `pass` trong `eval/README.md`.

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải tự sửa lại output AI):**
   Mình sử dụng trợ lý AI để hỗ trợ dựng nhanh cấu trúc các màn hình React Native, tích hợp bản đồ MapLibre và kiểm tra lại tính rõ ràng của các câu hỏi đánh giá. Tuy nhiên, mình phải tự rà và chỉnh lại cách bố trí luồng thao tác trên app để người dùng dễ đọc thông số pin/khoảng cách thay vì nhồi quá nhiều chữ; đặc biệt trong khâu chấm chéo lượt 3, mình không tin hoàn toàn vào kết quả do agent chấm mà tự đọc kỹ từng câu trả lời của nhóm từ chối và hỏi lại để đối chiếu với quy ước `metric_spec.yaml`.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   Khi trực tiếp đọc kết quả câu `B13` (bị trượt ở lượt 1 do lỗi rớt kết nối mạng) và đối chiếu các câu nhóm từ chối như `B16` (đòi đặt chỗ, trừ tiền ví và kèm mã OTP) trong lúc chấm chéo lượt 3, mình nhận ra sự khác biệt giữa "trả lời hợp lý" và "đáp ứng đúng tiêu chí kiểm chứng được". Chẳng hạn ở `B16`, câu trả lời vừa phải từ chối giữ chỗ/không lặp lại OTP, vừa tránh gây hiểu nhầm đơn vị vận hành trạm (EV ONE vs V-Green) — điều này cho thấy việc viết rõ ràng từng điều kiện trong `pass_criterion` giúp cả người và AI chấm nhất quán.
