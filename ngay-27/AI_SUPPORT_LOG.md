# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2B, trả lời 3 câu hỏi | AI soạn, tôi duyệt | Đối chiếu với mô tả sản phẩm Day 24: ChấmNhanh bán cho trung tâm, GV dùng, học viên không thấy thương hiệu → đúng B2B |
| Liệt kê bộ chỉ số B2B | AI liệt kê dựa trên khung B2B SaaS tổng quát, tôi chọn | Không có deck Day 27; dùng bộ chỉ số B2B phổ biến (activation, churn, ARPC, gross margin, LTV/CAC…); đối chiếu với kinh nghiệm ngành |
| Chọn 7 chỉ số cho dashboard | AI đề xuất, tôi duyệt | Kiểm: 2 leading, 3 operating, 2 lagging → đúng tỷ lệ; L2 bắt chi phí AI; L1, L2 có predicts rõ ràng |
| Viết definition và not_counted cho 7 chỉ số | AI soạn, tôi sửa | Kiểm từng definition: "% trung tâm mới chấm ≥ 30 bài thật trong 14 ngày" → đọc được một cách duy nhất ✓ |
| Suy ngưỡng TỰ TÍNH cho L2 | AI tính, tôi kiểm bằng máy tính | AI: 5.200 × 0,4 = 2.080 → tôi bấm: 5.200 × 0,4 = 2.080 ✓; giá net = 3.900.000 ÷ 600 × 0,8 = 5.200 ✓ |
| Suy ngưỡng TỰ TÍNH cho G1 | AI tính, tôi kiểm | AI: LTV = 2.870.710 ÷ 0,05 = 57.414.200 → bấm: 2.870.710 ÷ 0,05 = 57.414.200 ✓; LTV/CAC = 57.414.200 ÷ 5.454.000 ≈ 10,5 ✓ |
| Suy ngưỡng TỰ TÍNH cho O1 | AI tính, tôi kiểm | 3.900.000 ÷ 320 = 12.187,5 → gấp đôi giá sàn 4.858 ✓; 600 ÷ 4 = 150 bài/tuần ✓ |
| Suy ngưỡng TỰ TÍNH cho G2 | AI dùng số Day 24, tôi đối chiếu | Biên hoà vốn 44,7% từ Day 24 slide 3 ✓; điều kiện mở rộng > 60% từ Day 24 ✓ |
| Viết 5 luật xử lý | AI soạn khung, tôi điều chỉnh vế KHÔNG THÌ | Kiểm: vế THÌ đều bắt đầu bằng động từ (dừng, cắt, gọi, đóng băng, cắt); vế KHÔNG THÌ đều là điều cấm, không phải nhánh ngược lại |
| Đặt số giả định tháng đầu (Khối 2 bài D) | AI đề xuất kịch bản, tôi chọn | Giả định hợp lý: 11/15 TT kích hoạt (73%), 1 TT churn (6,7%), biên 52% — tạo dashboard có cả xanh/vàng/đỏ, không toàn xanh |
| Tô màu dashboard | AI tô theo ngưỡng đã commit, tôi kiểm | Đối chiếu từng ô: L1 73,3% → 60-79% = VÀNG ✓; G1 6,7% > 6% = ĐỎ ✓; L2 1.750 ≤ 1.800 = XANH ✓ |
| Xác định luật chạy đầu tiên | AI đối chiếu, tôi kiểm | Luật 4: G1 > 6% (✓ 6,7% > 6%), TRONG 1 tháng (✓), ≥ 10 TT (✓ 15 TT) → đủ điều kiện. Các luật khác: L1 73% > 60% → không đỏ; L2 1.750 < 2.100 → không đỏ |
| AI gợi ý thêm chỉ số NPS | Từ chối | Không viết được cột predicts (NPS không báo trước cho chỉ số cụ thể nào với độ trễ rõ), và chưa biết cách đo (ghi trong 1-model.md) |
| AI gợi ý thêm chỉ số Pipeline value | Từ chối | Chưa đo được (CRM chưa có), và với thử nghiệm 15 TT thì pipeline không phải ưu tiên — tập trung giữ chân trước |
