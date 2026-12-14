# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự nâng cấp và thanh toán gói 99.000đ/tháng. Gói miễn phí cho ghi tối đa 3 cuộc họp mỗi tháng.
- Ai dùng: Chính người dùng cá nhân cài app Keeply để ghi âm và lấy biên bản họp hằng tuần. Người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có bên trung gian. Keeply tiếp xúc trực tiếp với người dùng qua app (đăng ký, ghi biên bản, thanh toán).

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì khách hàng cá nhân tự trả tiền, tự mở app dùng hằng tuần và Keeply nắm trực tiếp toàn bộ trải nghiệm, dữ liệu lẫn thanh toán của họ.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt ngày đầu (L2) | Đo được hôm nay | Bảng sự kiện trong app (event đăng ký mới và event xuất xong biên bản đầu tiên trong 24 giờ). |
| Kích hoạt tuần đầu | Chưa đo được, làm được trong 2 tuần | Cần ghép log đăng ký với sự kiện hoàn tất biên bản thật trong 7 ngày đầu. |
| Giữ chân D7/D30 | Chưa đo được, làm được trong 2 tuần | Cần tách log sử dụng theo đúng từng ngày tuổi tài khoản (hiện mới gom theo tuần). |
| Giữ chân tuần 4 (L1) | Đo được hôm nay | Bảng cohort theo tuần của app, lọc những tài khoản có ít nhất 1 biên bản hoàn chỉnh trong tuần. |
| Tỷ lệ user có ≥ 2 cuộc họp/tuần | Chưa đo được, làm được trong 2 tuần | Cần đếm số cuộc họp khác nhau có biên bản hoàn chỉnh theo từng user mỗi tuần. |
| Tỷ lệ rời gói trả phí hằng tháng (G1) | Chưa đo được, làm được trong 2 tuần | Cần xuất danh sách thuê bao trả phí đầu kỳ và danh sách hủy/không gia hạn từ cổng thanh toán. |
| Chuyển đổi dùng thử sang trả tiền (O3) | Đo được hôm nay | Cổng thanh toán ghép với bảng tài khoản miễn phí/dùng thử trong app. |
| Tổng chi phí AI quy đổi mỗi thuê bao trả phí (O1) | Đo được hôm nay | Tính từ định mức chi phí AI trong Khối 1 kết hợp số lượng user trả phí và miễn phí trên hệ thống; đối soát thêm hóa đơn API cuối tháng. |
| Chi phí AI nhóm 10% trả phí dùng nặng nhất (O2) | Chưa đo được, làm được trong 2 tuần | Khối 1 mới có số bình quân (85.000đ); cần gắn tag user_id vào log gọi API AI để xếp hạng top 10% thực tế hằng tháng. |
| Tỷ trọng chi phí AI gói miễn phí / doanh thu | Đo được hôm nay | Số user miễn phí và user trả phí cuối kỳ kết hợp đơn giá 2.500đ/user miễn phí và giá gói 99.000đ từ Khối 1. |
| LTV/CAC thực thu | Chưa biết cách đo | Chưa đủ dữ liệu lịch sử nhiều tháng để đo vòng đời thực tế và chi phí phục vụ cộng dồn theo từng cohort; hiện mới ước lượng lý thuyết từ churn. |
| Hoàn vốn CAC gộp (G2) | Đo được hôm nay | Tính từ CAC 420.000đ, giá gói 99.000đ (Khối 1) và tổng chi phí AI quy đổi O1. |
