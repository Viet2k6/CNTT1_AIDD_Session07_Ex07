# Nhật ký giao việc — Session 07, Bài 07: Hỏi đáp và spec cho hạn mức giờ đặt phòng

- Họ tên: Trần Đăng Việt
- Lớp: CNTT1
- Ngày làm: 15/12/2026

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc `ex07/docs/request.md` và `starter-booking-app` (chưa viết code). Hãy hỏi mình từng câu một để làm rõ toàn bộ trường hợp biên cho tính năng hạn mức giờ đặt phòng theo tuần (ít nhất gồm: mức giờ, tuần tính từ thứ mấy, lịch đã hủy, đổi giờ làm dài thêm, người đã vượt hạn mức từ trước); mỗi câu nêu gợi ý nhưng để mình quyết định. | Agent lần lượt hỏi 7 câu theo từng lượt (hạn mức giờ, mốc bắt đầu tuần, lịch đã hủy, đổi giờ kéo dài thêm, người vượt hạn mức từ trước, hiển thị trên màn Đặt phòng, trường hợp ngoại lệ), mỗi câu có kèm lời khuyên ngắn. | Đọc và tự chốt từng câu (chọn khác lời khuyên ở câu 5 & 6, ghi "chưa biết, cần hỏi chị Linh" ở câu 7), ghi đầy đủ vào bảng hỏi đáp bên dưới. |
| 2 | Dựa đúng trên 7 câu đã chốt và dữ liệu mẫu của `starter-booking-app/server/db.js`, hãy viết `ex07/docs/specs/weekly-quota.md` đủ 5 phần (Vấn đề, Phạm vi, Hành vi, Tiêu chí nghiệm thu có tính tay số giờ của Nam tuần 14/12, Câu hỏi mở). Chưa viết code. | Tạo tệp `ex07/docs/specs/weekly-quota.md` đủ 5 phần, có 7 tiêu chí nghiệm thu kèm phép tính tay chi tiết trên dữ liệu mẫu của Nam (`1,0 + 1,5 = 2,5 giờ` trong tuần `14/12–20/12`), không sửa file code nào. | Đối chiếu từng câu trong bảng 7 câu đã chốt với từng mục trong spec; tự tính lại số giờ của Nam (`#1`: `09:00–10:00` = `1,0h`, `#2`: `14:00–15:30` = `1,5h`, tổng `2,5h`, còn `1,5h`) để chắc chắn bấm thử được. |

## 2. Bảng hỏi đáp và quyết định đã chốt

| Câu hỏi của agent | Khuyên | Bạn chọn | Lý do |
|---|---|---|---|
| 1. Hạn mức tối đa mỗi người trong một tuần là bao nhiêu giờ? | 4 giờ/tuần | 4 giờ/tuần (240 phút) | Phù hợp với dữ liệu mẫu của Nam (đang có 2,5 giờ trong tuần 14/12), dễ kiểm thử cả ca vừa chạm hạn mức (+1,5 giờ) lẫn ca vượt hạn mức (+2,0 giờ) |
| 2. Một tuần được tính từ thứ mấy đến thứ mấy? | Thứ Hai đến hết Chủ Nhật | Thứ Hai đến hết Chủ Nhật (theo trường `date`) | Khớp lịch làm việc hành chính Việt Nam và khớp tuần 14/12/2026 (Thứ Hai) – 20/12/2026 (Chủ Nhật) trong dữ liệu mẫu |
| 3. Lịch đã hủy (`cancelled_at IS NOT NULL`) có tính vào tổng giờ tuần không? | Không tính lịch đã hủy | Không tính lịch đã hủy | Thống nhất với `AGENTS.md` ("lịch đã hủy không giữ chỗ"); hủy lịch thì được hoàn lại giờ để đặt khung khác |
| 4. Khi đổi giờ (`reschedule`) làm lịch dài thêm thì tính hạn mức thế nào? | Trừ giờ lịch cũ rồi cộng giờ lịch mới; nếu vượt thì báo lỗi và giữ nguyên lịch cũ | Đồng ý: `(tổng - giờ cũ) + giờ mới <= 4 giờ`, vượt thì trả `400` và giữ nguyên lịch cũ | Không tính trùng giờ của chính lịch đang đổi, đồng thời ngăn việc lách hạn mức bằng cách đặt ngắn rồi đổi dài ra |
| 5. Nếu ai đó đã vượt hạn mức từ trước khi bật tính năng này thì xử lý sao? | Giữ nguyên lịch cũ, chỉ chặn đặt mới hoặc đổi giờ tăng thêm | **Khác lời khuyên một phần:** giữ nguyên lịch cũ (không tự hủy), chặn đặt mới và chặn mọi đổi giờ kéo dài thêm; chỉ cho hủy hoặc đổi giờ có thời lượng mới `<=` thời lượng cũ | An toàn cho các cuộc họp đã lên lịch, tránh gây bất ngờ cho người dùng, đồng thời vẫn cho phép họ rút ngắn hoặc dịch chuyển giờ mà không làm tăng tổng giờ |
| 6. Có cần hiển thị số giờ đã dùng / còn lại trên màn Đặt phòng không? | Chỉ báo lỗi khi vượt hạn mức lúc bấm Đặt phòng để giữ form gọn | **Khác lời khuyên:** hiển thị 1 dòng ngắn trên màn `Đặt phòng` (`Tuần 14/12 – 20/12: đã dùng 2,5 / 4 giờ (còn 1,5 giờ)`) | Giúp người dùng biết ngay mình còn bao nhiêu giờ trước khi điền form, tránh bấm đặt xong mới bị báo lỗi |
| 7. Có ngoại lệ cho quản lý hoặc cuộc họp toàn công ty vượt 4 giờ/tuần không? | Áp dụng chung 4 giờ cho mọi người ở bản 1 | **Chưa biết, cần hỏi chị Linh** (ghi vào mục Câu hỏi mở; bản 1 tạm áp dụng chung 4 giờ, chưa làm ngoại lệ) | Đây là quyết định chính sách nội bộ của nhóm, không nên tự đoán trước khi chị Linh xác nhận |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Ở bản nháp đầu của spec, mục Tiêu chí nghiệm thu chỉ ghi chung chung "Nam đặt thêm bị báo lỗi" mà chưa tính tay số giờ cụ thể từ `starter-booking-app/server/db.js`, và mục Hành vi chưa nêu rõ trường hợp người đã vượt hạn mức từ trước vẫn được đổi giờ nếu thời lượng mới `<=` thời lượng cũ.
- Phát hiện bằng cách nào: Đối chiếu trực tiếp từng mục của spec với 7 dòng quyết định trong bảng hỏi đáp và kiểm tra 3 bản ghi seed trong `starter-booking-app/server/db.js` (`#1`: `09:00–10:00` = `1,0h`, `#2`: `14:00–15:30` = `1,5h`, tổng `2,5h`).
- Đã xử lý và kiểm lại ra sao: Bổ sung đầy đủ phép tính tay cho Nam trong tuần `14/12–20/12` (Tiêu chí 1: `2,5 + 1,5 = 4,0h` đạt; Tiêu chí 2: `2,5 + 2,0 = 4,5h` báo lỗi `400`) và làm rõ quy tắc đổi giờ cho người đã vượt hạn mức ở Mục 3.4 & Tiêu chí 7 trong `docs/specs/weekly-quota.md`. Không viết code theo đúng quy tắc bài toán.
