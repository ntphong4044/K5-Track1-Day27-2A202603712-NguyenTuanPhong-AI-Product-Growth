# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: ChấmNhanh — trợ lý AI chấm bài viết tiếng Anh cho trung tâm ngoại ngữ
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt tuần đầu · hiện 73,3% · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt tuần đầu | Giả định: 11/15 TT = 73,3% | ≥ 80% / 60–79% / < 60% | TỰ TÍNH | G1 | VÀNG |
| BÁO SỚM | L2 | Chi phí AI mỗi bài | Giả định: 1.750đ | ≤ 1.800đ / 1.801–2.100đ / > 2.100đ | TỰ TÍNH | G2 | XANH |
| VẬN HÀNH | O1 | Bài chấm mỗi TT mỗi tuần | Giả định: 105 bài | ≥ 120 / 80–119 / < 80 | TỰ TÍNH | G1 | VÀNG |
| VẬN HÀNH | O2 | Tỷ lệ TT dùng nặng | Giả định: 3/15 = 20% | TỰ ĐO: chưa có mốc | TỰ ĐO | G2 | XÁM |
| VẬN HÀNH | O3 | Tỷ lệ sửa lại | Giả định: 15% | TỰ ĐO: chưa có mốc | TỰ ĐO | G1 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ tháng | Giả định: 1/15 TT = 6,7% | ≤ 5% / 5,1–6% / > 6% | TỰ TÍNH | | ĐỎ |
| KẾT QUẢ | G2 | Biên gộp sau chia ĐT | Giả định: 52% = (DT − AI cost − chia ĐT) ÷ DT | ≥ 60% / 50–59% / < 50% | TỰ TÍNH | | VÀNG |

## 5 luật (⏹ = luật ngừng)

1. L1 ⏹ NẾU L1 < 60% TRONG 2 đợt mới liên tiếp VÀ mỗi đợt ≥ 3 TT THÌ dừng ký thêm TT mới, chuyển sales sang hỗ trợ onboarding KHÔNG THÌ không ký thêm đối tác phân phối
2. L2 ⏹ NẾU L2 > 2.100đ TRONG 2 tuần liên tiếp THÌ dừng tính năng nhận xét chi tiết, kiểm tra log top 10% bài tốn token KHÔNG THÌ không tăng giá gói giữa hợp đồng
3. O1 NẾU O1 < 80 TRONG 3 tuần liên tiếp VÀ ≥ 5 TT THÌ gọi điện bottom 5 TT hỏi lý do KHÔNG THÌ không thêm tính năng mới để kéo usage
4. G1 NẾU G1 > 6% TRONG 1 tháng VÀ ≥ 10 TT THÌ đóng băng marketing, hỗ trợ 1-1 mỗi TT KHÔNG THÌ không giảm giá gói để giữ khách
5. G2 NẾU G2 < 50% TRONG 1 tháng THÌ cắt nhận xét > 200 từ, đàm phán lại chia ĐT 20%→15% KHÔNG THÌ không cắt chi phí kiểm tra người

- GUARDRAIL: Khi đẩy L1 lên, O3 không vượt 25%. Khi đẩy O1 lên, L2 không vượt 2.100đ.
- LUẬT CHẠY ĐẦU TIÊN: Luật 4 (G1), vì G1 giả định = 6,7% > ngưỡng đỏ 6% trong tháng đầu, trên 15 trung tâm (≥ 10). Hành động: đóng băng marketing, hỗ trợ 1-1 mỗi TT còn lại.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 (kích hoạt tuần đầu) | ≥ 60% (ít nhất 9/15 TT kích hoạt) | Log hệ thống: danh sách TT và số bài chấm trong 14 ngày đầu, export CSV | FIX — thiết kế lại quy trình onboarding: hướng dẫn tận tay qua video call, gọi điện nhắc ngày 3 và ngày 7 |
| Ngày 60 | O1 (bài chấm/TT/tuần) | ≥ 100 bài/tuần/TT trung bình | Báo cáo usage weekly export từ database, lọc TT đã kích hoạt | PIVOT — chuyển từ gói đếm bài sang gói đếm giáo viên (tính theo số GV dùng thay vì số bài) |
| Ngày 90 | G1 (churn tháng) | ≤ 5% trung bình 3 tháng | CRM: danh sách hợp đồng ký/huỷ theo tháng, có ngày và lý do huỷ | KILL — dừng thử nghiệm nếu churn > 10% hoặc chỉ còn ≤ 5 TT; nếu churn 5–10% → thu hẹp về 5 TT tốt nhất, chạy thêm 90 ngày |

- KILL CRITERIA: Nếu đến ngày 15/06/2027 (90 ngày sau khi bắt đầu thử nghiệm 15/03/2027), biên gộp sau chia < 45% hoặc chỉ còn ≤ 5 trung tâm đang trả tiền, dừng sản phẩm ChấmNhanh.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O2 · Tỷ lệ TT dùng nặng | Chạy 2 chu kỳ tháng để có baseline phân bố dùng nặng/nhẹ; cần query database đếm bài theo TT theo tháng | 15/05/2027 |
| O3 · Tỷ lệ sửa lại | Gắn event tracking khi GV sửa điểm/nhận xét; hiện log chỉ ghi bài được chấm, chưa ghi sửa; cần 1 sprint dev + 2 chu kỳ đo | 15/05/2027 |
