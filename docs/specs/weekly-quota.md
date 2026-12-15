# Spec: Hạn mức giờ đặt phòng theo tuần

- Họ tên: Trần Đăng Việt
- Lớp: CNTT1
- Ngày lập: 15/12/2026
- Trạng thái: Bản 1 (chưa viết code; còn 1 câu hỏi mở cần xác nhận với chị Linh)

## 1. Vấn đề

Một số thành viên giữ phòng họp quá nhiều giờ trong cùng một tuần khiến người khác không còn khung giờ đặt. Cần áp dụng hạn mức tổng thời lượng đặt phòng theo tuần cho mỗi người, đồng thời vẫn giữ nguyên dữ liệu lịch đã đặt trước đó và tôn trọng quy tắc hủy mềm (`cancelled_at`).

## 2. Phạm vi

- **Làm:**
  - Áp dụng hạn mức tối đa **4 giờ (240 phút) mỗi tuần** cho mỗi người (`owner`).
  - Tính tuần theo lịch hành chính từ **Thứ Hai đến hết Chủ Nhật** dựa trên trường `date` (`YYYY-MM-DD`) của lịch.
  - Kiểm tra hạn mức ở backend khi đặt mới (`POST /api/bookings`) và khi đổi giờ (`PATCH /api/bookings/:id/reschedule`).
  - Hiển thị dòng tóm tắt số giờ đã dùng / còn lại của tuần tương ứng với ngày đang chọn trên màn `Đặt phòng`.
- **Không làm (trong bản 1):**
  - Không tự động hủy các lịch đã đặt từ trước nếu người dùng đã vượt hạn mức trước khi áp dụng luật mới.
  - Không làm cơ chế xin duyệt vượt hạn mức hay phân quyền ngoại lệ cho quản lý (chờ chị Linh chốt ở mục 5).
  - Không gộp hạn mức giữa các người dùng khác nhau (lịch của Hà không ảnh hưởng hạn mức của Nam).

## 3. Hành vi

1. **Cách tính tuần và tổng thời lượng:**
   - Tuần được xác định từ Thứ Hai đến hết Chủ Nhật chứa ngày `date` của lịch đang xét (ví dụ ngày `2026-12-16` thuộc tuần `14/12/2026 – 20/12/2026`).
   - Thời lượng mỗi lịch tính bằng số phút giữa `start_time` và `end_time` (`endMinutes - startMinutes`).
   - Chỉ cộng các lịch của cùng `owner` trong tuần đó có `cancelled_at IS NULL`. **Lịch đã hủy (`cancelled_at IS NOT NULL`) không tính** vào hạn mức (hủy xong được hoàn lại giờ ngay).
2. **Đặt lịch mới (`POST /api/bookings`):**
   - Kiểm tra `tổng_giờ_đang_có + thời_lượng_lịch_mới <= 240 phút (4 giờ)`.
   - Nếu vượt quá 4 giờ: trả mã `400` với thông báo tiếng Việt nêu rõ số giờ đã dùng và còn lại, ví dụ `Vượt hạn mức 4 giờ/tuần (đã dùng 2,5 giờ, còn lại 1,5 giờ)`, không chèn dòng mới vào `bookings`.
3. **Đổi giờ làm dài thêm (`PATCH /api/bookings/:id/reschedule`):**
   - Tính tổng giờ dự kiến = `(tổng_giờ_đang_có_trong_tuần - thời_lượng_lịch_cũ) + thời_lượng_lịch_mới` (tức bỏ qua chính lịch đang đổi `id != :id`).
   - Nếu tổng dự kiến `> 240 phút` và `thời_lượng_lịch_mới > thời_lượng_lịch_cũ`: trả mã `400` với thông báo vượt hạn mức và **giữ nguyên lịch cũ** (không đánh dấu `cancelled_at`, không tạo lịch mới).
4. **Người đã vượt hạn mức từ trước (ví dụ đã có sẵn 4,5 giờ trong tuần):**
   - Toàn bộ lịch cũ vẫn giữ nguyên, không tự hủy.
   - Mọi yêu cầu đặt mới trong tuần đó đều bị từ chối (`400`).
   - Thao tác hủy lịch (`PATCH /api/bookings/:id/cancel`) hoặc đổi giờ có thời lượng mới **nhỏ hơn hoặc bằng** thời lượng cũ vẫn được phép (vì không làm tăng thêm tổng giờ trong tuần).
5. **Hiển thị hỗ trợ trên màn `Đặt phòng`:**
   - Khi người dùng chọn ngày trên form `Đặt phòng`, hiển thị một dòng thông tin ngắn cho tuần tương ứng, ví dụ: `Tuần 14/12 – 20/12: đã dùng 2,5 / 4 giờ (còn 1,5 giờ)` (nếu đã vượt từ trước thì ghi `còn 0 giờ`).

## 4. Tiêu chí nghiệm thu (tính tay trên dữ liệu mẫu `starter-booking-app`)

**Dữ liệu gốc của Nam trong tuần 14/12/2026 (Thứ Hai) – 20/12/2026 (Chủ Nhật):**
- Lịch `#1`: Phòng Sen, `2026-12-14`, `09:00–10:00` → **1,0 giờ (60 phút)**.
- Lịch `#2`: Phòng Mai, `2026-12-15`, `14:00–15:30` → **1,5 giờ (90 phút)**.
- *(Lịch `#3` của Hà `2026-12-14 13:30–14:30` không tính vào hạn mức của Nam.)*
- **Tổng hiện có của Nam trong tuần 14/12:** `1,0 + 1,5 = 2,5 giờ (150 phút)` → **còn lại 1,5 giờ (90 phút)**.

Các tiêu chí kiểm thử cụ thể:

1. **Đặt vừa chạm hạn mức (tính tay #1):** Từ dữ liệu gốc (`2,5 giờ`), Nam đặt thêm Phòng Trúc ngày `2026-12-16` (Thứ Tư), `09:00–10:30` (`1,5 giờ`). Tổng mới = `2,5 + 1,5 = 4,0 giờ <= 4,0 giờ` → trả `201`, hiện `Đã đặt phòng`, dòng trạng thái cập nhật `Tuần 14/12 – 20/12: đã dùng 4 / 4 giờ (còn 0 giờ)`.
2. **Đặt vượt hạn mức (tính tay #2):** Từ dữ liệu gốc (`2,5 giờ`), Nam đặt thêm Phòng Trúc ngày `2026-12-16`, `09:00–11:00` (`2,0 giờ`). Tổng mới = `2,5 + 2,0 = 4,5 giờ > 4,0 giờ` → trả `400` với lời báo `Vượt hạn mức 4 giờ/tuần (đã dùng 2,5 giờ, còn lại 1,5 giờ)`, `npm run show:bookings` không thêm dòng mới.
3. **Hủy lịch được hoàn lại giờ:** Từ dữ liệu gốc (`2,5 giờ`), Nam hủy lịch `#1` (`1,0 giờ`, `cancelled_at` được ghi). Tổng còn `1,5 giờ`. Sau đó Nam đặt Phòng Trúc ngày `2026-12-16`, `09:00–11:00` (`2,0 giờ`) → tổng `1,5 + 2,0 = 3,5 giờ <= 4,0 giờ` → trả `201`, đặt thành công.
4. **Đổi giờ kéo dài thêm làm vượt hạn mức:** Từ dữ liệu gốc (`2,5 giờ`), Nam đổi lịch `#1` (`09:00–10:00`, `1,0 giờ`) thành `09:00–12:00` (`3,0 giờ`). Tổng dự kiến = `(2,5 - 1,0) + 3,0 = 4,5 giờ > 4,0 giờ` → trả `400`, lịch `#1` giữ nguyên `09:00–10:00` và `cancelled_at = null`.
5. **Đổi giờ không vượt hạn mức:** Từ dữ liệu gốc (`2,5 giờ`), Nam đổi lịch `#1` (`1,0 giờ`) thành `09:00–11:00` (`2,0 giờ`). Tổng dự kiến = `(2,5 - 1,0) + 2,0 = 3,5 giờ <= 4,0 giờ` → trả `200`, hủy mềm `#1` và tạo lịch mới `09:00–11:00`.
6. **Tuần mới tính riêng từ Thứ Hai:** Từ dữ liệu gốc (`2,5 giờ` ở tuần `14/12–20/12`), Nam đặt Phòng Sen ngày `2026-12-21` (Thứ Hai tuần sau), `09:00–12:00` (`3,0 giờ`) → tổng tuần `21/12–27/12` là `3,0 giờ <= 4,0 giờ` → trả `201`, đặt thành công.
7. **Người đã vượt hạn mức từ trước:** Với người dùng đã có sẵn `4,5 giờ` trong tuần `14/12–20/12`: các lịch cũ vẫn hiển thị bình thường; đặt thêm `0,5 giờ` bị từ chối (`400`); đổi lịch `1,5 giờ` thành `2,0 giờ` bị từ chối (`400`); nhưng đổi lịch `1,5 giờ` thành `1,0 giờ` hoặc hủy lịch vẫn thành công (`200`).

## 5. Câu hỏi mở và đối chiếu với các quyết định đã chốt

- **Câu hỏi mở cần hỏi chị Linh:** Có trường hợp ngoại lệ nào được vượt hạn mức 4 giờ/tuần không (ví dụ quản lý, lễ tân hoặc cuộc họp toàn công ty)? Tạm thời bản 1 áp dụng chung 4 giờ cho mọi người và chưa làm phân quyền ngoại lệ.
- **Đối chiếu spec với 7 câu hỏi đáp đã chốt:**
  - Câu 1 (4 giờ/tuần) → khớp Mục 2 và Mục 3.1.
  - Câu 2 (tuần Thứ Hai–Chủ Nhật) → khớp Mục 3.1 và Tiêu chí 6.
  - Câu 3 (lịch đã hủy không tính) → khớp Mục 3.1 và Tiêu chí 3.
  - Câu 4 (đổi giờ trừ lịch cũ rồi cộng lịch mới) → khớp Mục 3.3 và Tiêu chí 4, 5.
  - Câu 5 (người đã vượt từ trước: giữ lịch cũ, chặn đặt mới và chặn kéo dài thêm, vẫn cho hủy/rút ngắn) → khớp Mục 3.4 và Tiêu chí 7.
  - Câu 6 (hiển thị dòng số giờ đã dùng/còn lại trên màn Đặt phòng) → khớp Mục 3.5 và Tiêu chí 1.
  - Câu 7 (ngoại lệ vượt hạn mức: chưa biết, cần hỏi chị Linh) → ghi rõ trong Mục 2 (Không làm) và Mục 5 (Câu hỏi mở).
