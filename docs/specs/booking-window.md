# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt xa nhất 14 ngày kể từ hôm nay (**tính cả** ngày thứ 14); hiện lời báo ghi rõ ngày xa nhất còn đặt được khi vượt.
- Không làm: hạn mức theo người; duyệt ngoại lệ; màn quản trị để đổi số ngày.

## Hành vi
- Khi đặt phòng với ngày quá xa (sau ngày thứ 14 kể từ hôm nay) hoặc ngày đã qua, máy chủ phải từ chối, không chỉ chặn trên màn hình.
- Khi vượt giới hạn ngày quá xa, lời báo ghi rõ ngày xa nhất còn đặt được.
- Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.

## Trường hợp biên
- Hôm nay đặt được. Ngày đã qua thì không.
- Ngày thứ 14 kể từ hôm nay **được tính** vào khoảng cho phép.
- Giới hạn phải được kiểm tra và từ chối tại máy chủ, không chỉ chặn trên màn hình Đặt phòng.

## Tiêu chí nghiệm thu
1. Đặt phòng cho hôm nay hoặc một ngày trong vòng 14 ngày kể từ hôm nay (tính cả ngày thứ 14) thì thành công.
2. Đặt phòng cho ngày đã qua thì máy chủ từ chối và báo lỗi.
3. Đặt phòng cho ngày sau ngày thứ 14 kể từ hôm nay thì máy chủ từ chối (không chỉ chặn trên màn hình) và hiện lời báo ghi rõ ngày xa nhất còn đặt được.
4. Lịch đã đặt từ trước vượt quá 14 ngày vẫn được giữ nguyên.

---

| STT | Câu trong spec | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
| --- | --- | --- | --- |
| 1 | Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt. | đổi điều đã chốt / thiếu | Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14; lời báo ghi rõ ngày xa nhất còn đặt được. |
| 2 | Nếu muốn, thêm màn quản trị để đổi số ngày. | tự thêm / đổi điều đã chốt | Không làm màn quản trị. |
| 3 | Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp. | bỏ ngỏ / thiếu | Máy chủ phải từ chối, không chỉ chặn trên màn hình; lời báo ghi rõ ngày xa nhất còn đặt được (khi quá xa); hôm nay đặt được, ngày đã qua thì không. |
| 4 | Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên. | bỏ ngỏ / đổi điều đã chốt | Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày. |
| 5 | Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không. | bỏ ngỏ / đổi điều đã chốt | Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14. |
| 6 | Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi. | tự thêm | Bỏ khỏi spec vì chưa được chốt trong buổi hỏi đáp. |
| 7 | Giới hạn được kiểm ở màn Đặt phòng. | thiếu / đổi điều đã chốt | Máy chủ phải từ chối, không chỉ chặn trên màn hình. |
| 8 | Đặt một ngày quá xa thì hệ thống xử lý hợp lý. | bỏ ngỏ | Máy chủ từ chối và trả về lời báo ghi rõ ngày xa nhất còn đặt được. |