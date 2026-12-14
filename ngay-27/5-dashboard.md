# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Tỷ lệ giữ chân tuần 4 (W4) · đợt 3 sau chiến dịch quảng cáo hiện 20% · ĐỎ.

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ giữ chân tuần 4 (W4) | Đợt 1: 37% · đợt 2: 34% · đợt 3: **20%** | ≥ 35% / ≥ 25% và < 35% / < 25% | NGÀNH | G1 · trễ 4–8 tuần | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ kích hoạt ngày đầu (D1) | 4.080 ÷ 12.000 = 34% | ≥ 40% / ≥ 30% và < 40% / < 30% | NGÀNH | L1 · trễ 3–4 tuần | VÀNG |
| VẬN HÀNH | O1 | Tổng chi phí AI quy đổi mỗi thuê bao trả phí | 28.000 + 22.500.000 ÷ 610 ≈ 64.885đ/tháng | ≤ 29.000đ/tháng / > 29.000đ và ≤ 39.000đ/tháng / > 39.000đ/tháng | TỰ TÍNH | G2 · trễ 1–4 tuần | ĐỎ |
| VẬN HÀNH | O2 | Chi phí AI bình quân nhóm 10% trả phí dùng nặng nhất | Chưa có log phí AI theo từng user | ≤ 85.000đ/tháng / > 85.000đ và ≤ 95.000đ/tháng / > 95.000đ/tháng | TỰ TÍNH | O1 · trễ 1–2 tuần | XÁM |
| VẬN HÀNH | O3 | Tỷ lệ chuyển đổi dùng thử sang trả tiền | 5,1% (số Khối 2) | ≥ 8% / ≥ 4% và < 8% / < 4% | NGÀNH | G2 · trễ 2–4 tuần | VÀNG |
| KẾT QUẢ | G1 | Tỷ lệ rời gói trả phí hằng tháng | 610 cuối kỳ, chưa có số đầu kỳ và số hủy | ≤ 5,55% / > 5,55% và ≤ 5,63% / > 5,63% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC gộp | 420.000 ÷ (99.000 − 64.885) ≈ 12,31 tháng | ≤ 5,92 tháng / > 5,92 và ≤ 6,00 tháng / > 6,00 tháng | TỰ TÍNH | — | ĐỎ |

Đọc số [Khối 2](../docs/08-khoi-2-so-thang-dau.md#bài-a--keeply-b2c): Đợt 3 sau chiến dịch quảng cáo tụt **17 điểm % ở W4** so với đợt 1 (20% vs 37%) và rơi tiếp xuống **13% ở W6**. Song song đó, 9.000 user miễn phí đốt khoảng **22,5 triệu đ/tháng** tiền AI trên chỉ 610 người trả phí, kéo O1 lên ~64.885đ và hoàn vốn lên ~12,31 tháng (ước tính từ số user Khối 2 và định mức Khối 1, chưa có hóa đơn thực).

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 25% TRONG 1 đợt quảng cáo đủ W4 THÌ dừng mua thêm user từ chiến dịch của đợt đỏ và rà lại chất lượng tệp theo kênh KHÔNG THÌ không tăng ngân sách quảng cáo hay mở rộng tệp.
2. ⏹ NẾU O1 > 39.000đ/tháng TRONG 1 kỳ đã chốt VÀ có hóa đơn hoặc số user hai gói THÌ dừng nới gói miễn phí, cắt lượt gọi AI trùng và lên phương án siết giới hạn free KHÔNG THÌ không kéo thêm user miễn phí hay tăng hạn mức gói free.
3. NẾU L2 < 30% TRONG 2 cohort tuần đủ 24 giờ VÀ mỗi cohort ≥ 100 tài khoản THÌ chỉnh onboarding nhắc cấp quyền micro đúng lúc vào họp và chạy A/B test KHÔNG THÌ không đếm mở app hay xem biên bản mẫu.
4. ⏹ NẾU O2 > 95.000đ/tháng TRONG 1 kỳ đã chốt VÀ có log xếp hạng top 10% THÌ tắt tự xử lý lại biên bản đã xong cho nhóm dùng nặng, chỉ chạy lại khi bấm tay KHÔNG THÌ không hạ chất lượng biên bản đầu tiên của toàn bộ user.
5. NẾU O3 < 4% TRONG 2 cohort tuần đủ 30 ngày VÀ mỗi cohort ≥ 100 tài khoản THÌ dời màn hình mời nâng cấp sang ngay sau biên bản thật đầu tiên và chạy A/B test KHÔNG THÌ không giảm giá đại trà hay mua thêm lượt dùng thử.

- GUARDRAIL: Khi tối ưu L2 hoặc L1, bắt buộc giữ O1 ≤ 29.000đ/tháng. Trong lúc O1 còn vượt mức này, chỉ thử nghiệm trên nhóm người dùng hiện có, không mở rộng kéo user mới.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹ chạy trước vì L1 của đợt 3 sau chiến dịch quảng cáo đã đủ W4 và chỉ đạt 20%, thấp hơn ngưỡng đỏ 25%.
- TÔI SẼ KHÔNG: Không tăng ngân sách quảng cáo hoặc mở rộng tệp nhắm mục tiêu khi W4 của đợt quảng cáo còn dưới 25%.

Ngay sau Luật 1, Luật 2 ⏹ cũng đã đủ điều kiện kích hoạt vì O1 ước tính 64.885đ/tháng vượt xa ngưỡng đỏ 39.000đ/tháng. L2 (34%) và O3 (5,1%) đang ở vùng vàng nên Luật 3 và 5 chưa chạy; Luật 4 chờ log chi phí theo từng tài khoản.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 · 13/01/2027 | L2 · Mức tăng kích hoạt ngày đầu giữa luồng cấp quyền micro mới và nhóm đối chứng | ≥ +6 điểm % | Báo cáo A/B test trên cohort đủ 24 giờ, có tử số, mẫu số từng nhánh | FIX — sửa bước cấp quyền rụng nhiều nhất và chạy lại A/B test một lần duy nhất |
| Ngày 60 · 12/02/2027 | L1 · Tỷ lệ giữ chân W4 của cohort quảng cáo sau khi sửa onboarding và lọc tệp | ≥ 35% | Báo cáo cohort W4 tách theo từng nguồn quảng cáo trong hệ thống analytics | PIVOT — chuyển tệp mục tiêu sang nhóm đi làm có lịch họp cố định hằng tuần, test trên tệp sẵn có |
| Ngày 90 · 14/03/2027 | G2 · Thời gian hoàn vốn CAC gộp tính theo hóa đơn AI thực tế | ≤ 6,00 tháng | Bảng đối soát hóa đơn AI tháng 2 (gói free + trả phí), số thuê bao cuối kỳ và phép tính G2 | KILL — dừng hẳn kênh tăng trưởng bằng quảng cáo trả phí hiện tại |

- KILL CRITERIA: Đến ngày 14/03/2027, dừng hẳn kênh quảng cáo trả phí nếu G2 tính từ hóa đơn AI thực tế vẫn vượt 6,00 tháng.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O2 · Chi phí AI nhóm 10% trả phí dùng nặng nhất | Kỹ sư gắn user_id vào log gọi API AI, đối soát đơn giá theo hóa đơn nhà cung cấp rồi xếp hạng top 10%. | 28/12/2026 |
| G1 · Tỷ lệ rời gói trả phí hằng tháng | Finance xuất danh sách thuê bao trả phí đầu kỳ từ cổng thanh toán, đối chiếu với danh sách hủy và cuối kỳ. | 28/12/2026 |
