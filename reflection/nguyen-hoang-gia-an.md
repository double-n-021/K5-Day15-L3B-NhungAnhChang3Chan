# Reflection — Nguyễn Hoàng Gia An

> Làm ở guide bước 5.3. Mỗi người một file: chép file này thành `reflection/<ten-khong-dau>.md` (viết thường, không dấu). Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   - Thành viên nhóm `NhungAnhChang3Chan` (MSHV: `2A202603799`), phụ trách thu thập & mở rộng dữ liệu trạm sạc Hà Nội từ OpenStreetMap (`data/hanoi_stations.json`, `data/hanoi_moto_stations.json`, commit `babf12d`) và hoàn thiện kiến trúc hệ thống (`spec.md`, commit `aa56a39`).
   - Huấn luyện và tích hợp mô hình điều phối đội xe **CTDE MAPPO + 3-Layer Guardrails** vào backend (`rl_ppo_ev/`, `codebase/mappo_policy.py`, `codebase/guardrails.py`, `models/best_mappo_*.pt`, commits `3fd9d90`, `a47ba34`).
   - Tích hợp dữ liệu thực tế **live OSRM Table API** và **Open-Meteo** để tính khoảng cách đường bộ một chiều và hiệu chỉnh thời gian di chuyển nội đô Hà Nội (`codebase/tools.py`, `codebase/api_server.py`, commits `fb98be7`, `ba7bc65`, `5f83938`).
   - Xây dựng & sửa lỗi giao diện mobile React Native (hiển thị markdown tiếng Việt, luồng 3 bước HITL, đồng bộ `origin` và trạm đã chốt vào màn hình dẫn đường tại `mobile/src/components/shared/MarkdownText.tsx`, `mobile/app/(tabs)/journey.tsx`, `mobile/app/navigation.tsx`, `mobile/src/stores/useChargePilotStore.ts`, commits `c775fc0`, `ed50a5f`, `51b33a7`, `34f49a6`, `455a419`) và đóng góp slide thuyết trình (`slides/ChargePilot-thuyet-trinh.pdf`, commit `0bc12a5`).

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   - Mình sử dụng **Antigravity / Codex** để hỗ trợ viết nhanh script cào dữ liệu OSM & xây ma trận OSRM (`rl_ppo_ev/`), triển khai môi trường huấn luyện MAPPO/IPPO trên Kaggle, viết bộ unit test hợp đồng API & guardrails (`codebase/test_mappo_guardrails.py`) và rà soát bug luồng state trên app mobile.
   - **Những chỗ phải kiểm chứng và sửa lại output AI:** Khi AI dùng công thức Haversine × 1.3 và tốc độ OSRM lý tưởng, quãng đường và thời gian bị lệch xa thực tế nội đô Hà Nội (ví dụ đi Hồ Gươm thực tế 17 km / 40 phút nhưng app báo 14,4 km / 18 phút), nên mình phải tự đo kiểm đối chiếu thực tế rồi yêu cầu nối live OSRM và hiệu chỉnh vận tốc đô thị (`5f83938`, `34f49a6`).
   - Trên app Android thực tế, code ban đầu AI sinh ra dùng `fontWeight: '700'` không in đậm được font tiếng Việt `BeVietnamPro` và để hàm `recompute()` ghi đè mất trạm API khiến màn hình dẫn đường nhảy sai từ 8 km lên 24 km — phải tự test thực tế trên điện thoại để khoanh vùng và sửa triệt để (`c775fc0`, `455a419`).

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   - Ở lượt đánh giá 1 (`eval/run-1.csv`), câu thử **`B13`** (*"Pin 30%, VF e34, đang ở Phố Cổ. Tối nay đi chơi tiếp."*) bị trượt (`pass=0`) do lỗi ngắt kết nối API đột ngột (`URLError: [WinError 10054]`) trong khi `codebase/ai.py` chưa có retry/fallback, khiến tài xế nhận về câu trả lời rỗng.
   - Bên cạnh đó, ở lượt đo lại trước CP4 (`eval/run-3.csv`), hai câu **`B07` và `B09`** trượt tiêu chí trạm hạng 1 (`ST_TX_0x` / `ST_HM_01`) ngay sau khi nhóm mở rộng dữ liệu lên 191 trạm thật từ OSM (`4971eec`) vì xuất hiện trạm OSM mới gần vị trí người dùng hơn các mã trạm tĩnh ban đầu.
   - **Bài học rút ra:** Thứ nhất, với ứng dụng thời gian thực cho người đang lái xe, mọi lời gọi LLM/API bên ngoài bắt buộc phải có retry, timeout và cơ chế fallback an toàn ở tầng code (nhờ bổ sung mà lượt `eval/run-2.csv` đạt `29/29 = 100%`). Thứ hai, khi đưa dữ liệu sống (OSM/OSRM) vào sản phẩm, bộ benchmark cần chấm theo **tiêu chí vật lý đúng** (trạm gần nhất theo đường bộ thực tế, còn trống, đủ tầm an toàn) thay vì khóa cứng một mã trạm cố định, để test phản ánh đúng chất lượng sản phẩm ngoài đời thực.
