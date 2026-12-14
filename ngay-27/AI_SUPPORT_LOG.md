# Nhật ký hỗ trợ AI

Tôi tự chọn bài A (Keeply), tự dựng khung mô hình, bộ 7 chỉ số, các phép tính kinh tế đơn vị từ Khối 1 và 5 luật xử lý trước, sau đó dùng AI như một người phản biện để soi lỗ hổng định nghĩa, kiểm tra chéo công thức và red-team các luật.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2C và rà 12 chỉ số ở Trạm 1 | Tôi tự chốt trước, AI soi lại | AI hỏi lại xem Keeply có phải B2B2C khi cá nhân dùng cho họp công ty không; tôi giữ nguyên B2C vì cá nhân tự trả tiền và không có tổ chức trung gian ký hợp đồng. |
| Chọn 7 chỉ số và siết cột `not_counted` ở Trạm 2 | Tôi viết khung 7 chỉ số, AI phản biện | AI đề xuất thêm NPS và DAU/MAU; tôi **từ chối** cả hai vì NPS không có cột `predicts` rõ độ trễ, còn Keeply theo nhịp họp tuần nên DAU/MAU dễ gây nhiễu. Chỉ giữ lại góp ý siết `not_counted` (loại biên bản mẫu và lượt chỉ mở app). |
| Tính ngưỡng TỰ TÍNH từ Khối 1 (O1, O2, G1, G2) | Tôi tự tính trên bảng tính, AI kiểm chéo | AI từng tính thử LTV trên doanh thu 99.000đ thay vì lãi gộp 71.000đ nên ra churn trần cao hơn thực tế; tôi tự bấm máy tính lại trên lãi gộp 71.000đ và 70.000đ để chốt mốc 5,63% và 5,55%, đồng thời tự tính lại trần nhóm 10% dùng nặng ra 95.000đ. |
| Red-team 5 luật xử lý ở Trạm 4 | Tôi viết 5 luật trước, AI tìm false positive | AI chỉ ra Luật 3 (L2) và Luật 5 (O3) dễ dính nhiễu nếu chỉ nhìn 1 tuần ít khách; tôi thêm điều kiện 2 cohort tuần liên tiếp và cỡ mẫu ≥ 100 tài khoản. Tôi **từ chối** gợi ý của AI về việc hạ chất lượng model cho toàn bộ user khi O2 đỏ vì sẽ làm tụt kích hoạt, và viết lại thành vế `KHÔNG THÌ` của Luật 4. |
| Soát 3 cổng 90 ngày và tô màu Khối 2 | Tôi tự tính Khối 2 và tô màu, AI soát chéo logic | Tôi tự tính O1 (64.885đ/tháng) và G2 (12,31 tháng) từ Khối 2, đối chiếu đúng ngưỡng đã commit trước đó. AI nhắc kiểm tra cổng Ngày 30 không được gắn doanh thu; tôi giữ cổng học bằng A/B test tăng L2 (+6 điểm %) và giữ nguyên 2 chỉ số chưa có log (O2, G1) ở màu XÁM. |
