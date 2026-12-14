# Trạm 4 · Luật xử lý

Nếu nhiều luật cùng chạm ngưỡng, ưu tiên chạy theo thứ tự từ 1 đến 5: khóa vòi mua user kém chất lượng trước để chặn tiền chảy máu, sau đó mới xử lý chi phí AI trên tệp đang có.

## Luật 1 · L1 ⏹

- NẾU: L1 < 25%
- TRONG: 1 đợt thu hút bằng quảng cáo đã đủ W4
- THÌ: Dừng mua thêm người dùng từ chiến dịch của đợt đỏ và giao PM Growth rà lại nguồn quảng cáo, tỷ lệ D1 và W4 để tìm chỗ rơi.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo hoặc mở rộng tệp nhắm mục tiêu khi W4 của đợt quảng cáo còn dưới 25%.

## Luật 2 · O1 ⏹

- NẾU: O1 > 39.000đ/tháng
- TRONG: 1 kỳ tháng đã chốt số liệu
- VÀ: Có hóa đơn AI hoặc số tài khoản cuối tháng của cả hai gói để tính chi phí quy đổi.
- THÌ: Dừng mọi đề xuất nới hạn mức gói miễn phí, rà log cắt các lượt gọi AI bị lặp và lên phương án siết giới hạn 3 cuộc họp/tháng.
- KHÔNG THÌ: Không chi thêm quảng cáo kéo user miễn phí hoặc tăng hạn mức gói free để làm đẹp số kích hoạt.

## Luật 3 · L2

- NẾU: L2 < 30%
- TRONG: 2 cohort tuần liên tiếp đã đủ 24 giờ
- VÀ: Mỗi cohort có ít nhất 100 tài khoản mới.
- THÌ: Sửa luồng onboarding bằng cách nhắc cấp quyền micro đúng lúc người dùng bấm bắt đầu họp và chạy A/B test với nhóm đối chứng.
- KHÔNG THÌ: Không tính lượt mở app hay xem biên bản mẫu vào tỷ lệ kích hoạt để làm xanh chỉ số.

## Luật 4 · O2 ⏹

- NẾU: O2 > 95.000đ/tháng
- TRONG: 1 kỳ tháng đã chốt
- VÀ: Có log chi phí theo từng tài khoản trả phí để xếp hạng đủ nhóm top 10%.
- THÌ: Dừng cơ chế tự động chạy lại các biên bản đã xong cho nhóm dùng nặng, chỉ xử lý lại khi người dùng bấm yêu cầu thủ công.
- KHÔNG THÌ: Không hạ chất lượng model biên bản đầu tiên của toàn bộ người dùng để bù tiền cho nhóm 10% dùng nặng.

## Luật 5 · O3

- NẾU: O3 < 4%
- TRONG: 2 cohort tuần liên tiếp đã đủ 30 ngày
- VÀ: Mỗi cohort có ít nhất 100 tài khoản dùng thử lần đầu.
- THÌ: Dời màn hình mời nâng cấp sang ngay sau khi người dùng nhận biên bản họp thật đầu tiên và chạy A/B test với nhóm đối chứng.
- KHÔNG THÌ: Không giảm giá đại trà hay đốt thêm tiền mua lượt dùng thử khi chưa biết khách rụng ở bước nào.

## Guardrail

- Khi tối ưu L2 hoặc L1, bắt buộc giữ O1 ≤ 29.000đ/tháng. Trong lúc O1 còn vượt mức này, chỉ thử nghiệm cải tiến trên nhóm người dùng hiện có, không mở rộng quy mô kéo user mới.
