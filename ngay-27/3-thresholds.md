# Trạm 3 · Ngưỡng

Các ngưỡng bên dưới được đặt dựa trên kinh tế đơn vị ở [Khối 1](../docs/02-bon-de.md#bài-a--keeply-b2c) và benchmark ngành B2C (kiểm tra ngày 14/12/2026). Khi tô màu, đối chiếu bằng số chưa làm tròn.

### Ghi chú về các ngưỡng tham chiếu NGÀNH

- **L1 (W4 Retention):** Tham khảo [RevenueCat · AI App Retention Study](https://www.revenuecat.com/blog/growth/ai-app-retention-study) về tỷ lệ duy trì của các app AI. Vì Keeply phục vụ nhịp họp hằng tuần, tôi đặt 35% làm mức xanh (nhóm giữ được thói quen) và 25% làm sàn đỏ để dừng mua thêm user.
- **L2 (D1 Activation):** Tham khảo [Userpilot · SaaS Product Metrics Benchmark](https://userpilot.com/blog/user-activation-for-saas/) (trung bình product-led khoảng 34,6%). Tôi đặt dải vàng 30–40% cho hành động hoàn tất biên bản đầu trong 24 giờ để sớm phát hiện lỗi onboarding trước khi chờ đủ W4.
- **O3 (Dùng thử → trả tiền):** Tham khảo [RevenueCat · State of Subscription Apps 2026](https://www.revenuecat.com/state-of-subscription-apps) với trung vị nhóm app AI quanh 8,5%. Tôi chọn mốc xanh ≥ 8% và đỏ < 4% (gần nửa trung vị) làm tín hiệu cần sửa phễu chuyển đổi.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ giữ chân tuần 4 (W4) | ≥ 35% | ≥ 25% và < 35% | < 25% | NGÀNH: [RevenueCat, AI App Retention Study 2026](https://www.revenuecat.com/blog/growth/ai-app-retention-study) · kiểm tra 14/12/2026 | Mức 35% giữ được thói quen họp lặp lại của app B2C, còn dưới 25% cho thấy kênh kéo sai tệp khách. |
| L2 | Tỷ lệ kích hoạt ngày đầu (D1) | ≥ 40% | ≥ 30% và < 40% | < 30% | NGÀNH: [Userpilot SaaS Product Metrics Benchmark](https://userpilot.com/blog/user-activation-for-saas/) · kiểm tra 14/12/2026 | Dải 30–40% bám sát trung vị kích hoạt PLG (34,6%), giúp phát hiện nghẽn onboarding trước W4 cả tháng. |
| O1 | Tổng chi phí AI quy đổi mỗi thuê bao trả phí | ≤ 29.000đ/tháng | > 29.000đ và ≤ 39.000đ/tháng | > 39.000đ/tháng | TỰ TÍNH: xem phép tính O1 · Khối 1 | Vượt 29.000đ là vỡ hạn hoàn vốn 6 tháng, còn vượt 39.000đ sẽ đẩy hoàn vốn quá 7 tháng nên phải dừng mở rộng ngay. |
| O2 | Chi phí AI bình quân nhóm 10% trả phí dùng nặng nhất | ≤ 85.000đ/tháng | > 85.000đ và ≤ 95.000đ/tháng | > 95.000đ/tháng | TỰ TÍNH: xem phép tính O2 · Khối 1 | Nhóm 10% vượt 95.000đ sẽ ăn hết 1.000đ biên dự phòng của toàn hệ thống dù 90% khách còn lại không đổi. |
| O3 | Tỷ lệ chuyển đổi dùng thử sang trả tiền | ≥ 8% | ≥ 4% và < 8% | < 4% | NGÀNH: [RevenueCat State of Subscription Apps 2026, AI apps](https://www.revenuecat.com/state-of-subscription-apps#ai-apps) · kiểm tra 14/12/2026 | Mốc xanh 8% tiệm cận trung vị app AI (8,5%), còn tụt dưới 4% (gần nửa trung vị) báo hiệu phễu nâng cấp có vấn đề. |
| G1 | Tỷ lệ rời gói trả phí hằng tháng | ≤ 5,55% | > 5,55% và ≤ 5,63% | > 5,63% | TỰ TÍNH: xem phép tính G1 · Khối 1 | Churn vượt 5,63% làm LTV gộp tụt xuống dưới mức 3×CAC ngay cả khi chi phí AI đang ở mức nền. |
| G2 | Thời gian hoàn vốn CAC gộp | ≤ 5,92 tháng | > 5,92 và ≤ 6,00 tháng | > 6,00 tháng | TỰ TÍNH: xem phép tính G2 · Khối 1 | Mốc 5,92 tháng là nhịp hoàn vốn nền của Khối 1, còn trên 6 tháng là trượt thẳng mục tiêu công ty. |

## Phép tính TỰ TÍNH

Số liệu đầu vào từ [Khối 1 · Keeply](../docs/02-bon-de.md#bài-a--keeply-b2c): giá gói 99.000đ/tháng, chi phí AI trả phí TB 28.000đ, top 10% dùng nặng 85.000đ, user miễn phí 2.500đ/tháng, CAC 420.000đ, mục tiêu LTV/CAC ≥ 3 và hoàn vốn ≤ 6 tháng.

### O1

- Lãi gộp cơ sở mỗi người trả phí (chưa tính gánh free) = 99.000 − 28.000 = 71.000đ/tháng.
- Muốn hoàn vốn CAC 420.000đ trong ≤ 6 tháng, lãi gộp tối thiểu = 420.000 ÷ 6 = 70.000đ/tháng → trần tổng chi phí AI màu xanh = 99.000 − 70.000 = 29.000đ/tháng.
- Nếu chấp nhận mức cảnh báo vàng tối đa 7 tháng hoàn vốn, lãi gộp = 420.000 ÷ 7 = 60.000đ/tháng → trần vàng = 99.000 − 60.000 = 39.000đ/tháng; trên 39.000đ là đỏ.
- Dư địa xanh dành cho chi phí gói miễn phí chỉ còn 29.000 − 28.000 = 1.000đ/người trả phí/tháng (tức 1.000 ÷ 2.500 = 0,4 user miễn phí trên 1 người trả phí).

### O2

- Trong mức bình quân 28.000đ, phần đóng góp của 90% user còn lại = 28.000 − 0,10 × 85.000 = 19.500đ/thuê bao/tháng.
- Xanh giữ ở mức nền 85.000đ. Giả sử 90% còn lại giữ nguyên, để tổng chi phí AI không vượt trần 29.000đ thì nhóm 10% tối đa = (29.000 − 19.500) ÷ 0,10 = 95.000đ/tháng (trần vàng; vượt 95.000đ là đỏ).

### G1

- Để đạt LTV/CAC ≥ 3, LTV gộp cần đạt = 3 × 420.000 = 1.260.000đ.
- Với lãi gộp cơ sở 71.000đ/tháng (tính trên lãi gộp, không tính trên doanh thu 99.000đ), thời gian ở lại trung bình cần có = 1.260.000 ÷ 71.000 ≈ 17,75 tháng → churn tối đa = 71.000 ÷ 1.260.000 × 100% ≈ 5,63%.
- Ở mức lãi gộp tối thiểu 70.000đ/tháng (tại trần O1 xanh), churn tối đa = 70.000 ÷ 1.260.000 × 100% ≈ 5,5556% → làm tròn xuống 5,55% làm mốc xanh, từ trên 5,55% đến 5,63% là vàng, trên 5,63% là đỏ.

### G2

- Hoàn vốn nền theo Khối 1 = 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,9155 tháng → đặt mốc xanh ≤ 5,92 tháng.
- Tại trần O1 xanh (29.000đ), hoàn vốn = 420.000 ÷ (99.000 − 29.000) = 6,00 tháng → mốc vàng tối đa 6,00 tháng, vượt 6,00 tháng là đỏ.
