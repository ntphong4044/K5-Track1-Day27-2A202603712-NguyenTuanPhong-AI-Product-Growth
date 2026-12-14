# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Trung tâm ngoại ngữ ký hợp đồng tháng (3.900.000 đ/tháng cho gói 600 bài), thanh toán qua chuyển khoản. Đối tác phân phối giới thiệu trung tâm và nhận 20% doanh thu.
- Ai dùng: Giáo viên và quản lý trung tâm sử dụng hằng ngày — nộp bài viết của học viên, nhận kết quả chấm theo 4 tiêu chí, xem thống kê lớp. Giáo viên là người mở sản phẩm, không phải học viên.
- Chạm người dùng cuối: Học viên nhận kết quả chấm qua giao diện do trung tâm cung cấp, nhưng trung tâm white-label — học viên không thấy thương hiệu ChấmNhanh, chúng tôi không có dữ liệu liên hệ trực tiếp với học viên. Không chạm trực tiếp người dùng cuối.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ trung tâm ngoại ngữ (ký hợp đồng tháng), giáo viên là người dùng trực tiếp, và chúng tôi không chạm được học viên — trung tâm white-label giao diện, không hiện thương hiệu ChấmNhanh.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Thời gian kích hoạt (Time-to-first-value) | Đo được hôm nay | Log hệ thống: ngày ký − ngày chấm bài thật đầu tiên |
| Tỷ lệ kích hoạt (Activation rate) | Đo được hôm nay | Log hệ thống: đếm TT chấm ≥ 30 bài trong 14 ngày đầu |
| Seat utilization (tỷ lệ GV dùng) | Chưa đo được, làm được trong 2 tuần | Cần gắn event login theo tài khoản giáo viên; hiện chỉ đếm theo trung tâm |
| Bài chấm mỗi TT / tuần | Đo được hôm nay | Database: đếm bài chấm group by trung tâm, tuần |
| Chi phí AI mỗi bài | Đo được hôm nay | Log API: tổng chi phí token + chi phí kiểm tra ÷ tổng bài; Khối 1 Day 24: 1.619 đ |
| Tỷ lệ sửa lại (teacher override) | Đo được hôm nay | Log hệ thống: đếm bài giáo viên sửa điểm/nhận xét ÷ tổng bài |
| Tỷ lệ TT dùng nặng (vượt gói) | Đo được hôm nay | Database: đếm TT chấm > 600 bài/tháng |
| NPS / CSAT | Chưa biết cách đo | Chưa có khảo sát in-app; cần thiết kế flow khảo sát sau chấm bài, chưa rõ tỷ lệ trả lời |
| Pipeline value | Chưa đo được, làm được trong 2 tuần | Cần CRM: hiện theo dõi bằng spreadsheet, chuyển sang CRM mất ~2 tuần |
| Churn rate (tỷ lệ rời bỏ) | Đo được hôm nay | CRM: TT huỷ hoặc không gia hạn ÷ TT đầu kỳ |
| Doanh thu bình quân / khách (ARPC) | Đo được hôm nay | Hoá đơn: tổng doanh thu ÷ số TT; Khối 1 Day 24: ~5.210.000 đ/tháng |
| Biên gộp sau chia đối tác | Đo được hôm nay | Khối 1 Day 24: 55,1%; tính từ hoá đơn + log chi phí AI + chia ĐT 20% |
| LTV / CAC | Đo được hôm nay | Khối 1 Day 24: 11,4 lần (cơ sở), 2,9 lần (xấu) |
| Expansion revenue | Chưa biết cách đo | Chưa có cơ chế upsell rõ ràng; phí vượt gói là mở rộng tự nhiên nhưng chưa tách riêng trong báo cáo |
