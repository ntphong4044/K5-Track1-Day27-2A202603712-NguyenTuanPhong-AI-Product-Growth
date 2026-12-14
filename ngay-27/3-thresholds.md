# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

Khối 1 (Day 24 — ChấmNhanh): Giá 3.900.000 đ/tháng (600 bài), phí vượt 5.500 đ/bài, chi phí AI 1.619 đ/bài, biên gộp 68,9%, biên sau chia ĐT 55,1%, CAC hoàn vốn 1,9 tháng, LTV/CAC = 11,4 (cơ sở). Thử nghiệm 15 trung tâm, điều kiện mở rộng: churn < 5%, biên gộp > 60%.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu | ≥ 80% | 60–79% | < 60% | TỰ TÍNH: xem phép tính L1 | Thử nghiệm 15 TT, cần giữ ≥ 12 → tối đa 3 TT không kích hoạt; dưới 60% là > 6 TT nguy cơ, thử nghiệm thất bại |
| L2 | Chi phí AI mỗi bài | ≤ 1.800đ | 1.801–2.100đ | > 2.100đ | TỰ TÍNH: xem phép tính L2 | Giá net mỗi bài = 5.200đ; chi phí > 2.100đ → biên gộp sau chia < 60% — dưới điều kiện mở rộng Day 24 |
| O1 | Bài chấm mỗi TT mỗi tuần | ≥ 120 | 80–119 | < 80 | TỰ TÍNH: xem phép tính O1 | Gói 600 bài/tháng = 150/tuần; dưới 80 (53% gói) → TT trả > 12.000đ/bài thực tế, cảm thấy không đáng → churn |
| O2 | Tỷ lệ TT dùng nặng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/03/2027, dự kiến có mốc ngày 15/05/2027 | Chưa có baseline — cần 2 tháng vận hành để biết phân bố dùng nặng/nhẹ bình thường |
| O3 | Tỷ lệ sửa lại | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/03/2027, dự kiến có mốc ngày 15/05/2027 | Chưa biết tỷ lệ GV sửa bình thường là bao nhiêu — cần baseline 2 tháng |
| G1 | Tỷ lệ rời bỏ tháng | ≤ 5% | 5,1–6% | > 6% | TỰ TÍNH: xem phép tính G1 | Day 24: điều kiện mở rộng churn < 5%; luật xử lý dừng mở rộng ở > 6%; kịch bản xấu LTV/CAC = 2,9 — gần giới hạn |
| G2 | Biên gộp sau chia ĐT | ≥ 60% | 50–59% | < 50% | TỰ TÍNH: xem phép tính G2 | Day 24: điều kiện mở rộng biên > 60%; hoà vốn ở 44,7% — dưới 50% là vùng nguy hiểm sát hoà vốn |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L1

Thử nghiệm 15 trung tâm, mục tiêu giữ ≥ 12 TT sau 6 tháng.
- Tối đa mất = 15 − 12 = 3 TT
- TT không kích hoạt có nguy cơ rời bỏ cao gấp 3× (kinh nghiệm B2B SaaS)
- Nếu kích hoạt < 60% → > 6 TT không kích hoạt → 6 × 3 = 18 "đơn vị rủi ro" → vượt xa ngưỡng mất 3 TT
- Nếu kích hoạt ≥ 80% → ≤ 3 TT không kích hoạt → 3 × 3 = 9 "đơn vị rủi ro" → còn kiểm soát được
- Đỏ < 60%, Vàng 60–79%, Xanh ≥ 80%

### L2

Mục tiêu: biên gộp sau chia đối tác ≥ 60% (điều kiện mở rộng Day 24).
- Giá gói 600 bài = 3.900.000 đ → giá mỗi bài = 3.900.000 ÷ 600 = 6.500 đ
- Sau chia đối tác 20% = 6.500 × 0,8 = 5.200 đ net/bài
- Biên gộp = (5.200 − chi phí) ÷ 5.200
- Muốn biên ≥ 60% → chi phí ≤ 5.200 × 0,4 = 2.080 đ → làm tròn đỏ > 2.100 đ
- Muốn biên ≥ 65% → chi phí ≤ 5.200 × 0,35 = 1.820 đ → làm tròn vàng > 1.800 đ
- Hiện tại: 1.619 đ → biên = (5.200 − 1.619) ÷ 5.200 = 68,9% ✓

### O1

Gói 600 bài/tháng → trung bình mỗi tuần = 600 ÷ 4 = 150 bài.
- Nếu TT dùng < 80 bài/tuần → 80 × 4 = 320 bài/tháng → 53% gói
- Giá thực tế mỗi bài = 3.900.000 ÷ 320 = 12.188 đ/bài — gấp đôi giá sàn 4.858 đ
- Khách cảm thấy trả quá đắt → nguy cơ churn cao
- Đỏ < 80 (dưới 53% gói), Vàng 80–119 (53–79%), Xanh ≥ 120 (≥ 80% gói)

### G1

Mục tiêu Day 24: điều kiện mở rộng churn < 5%; luật xử lý dừng mở rộng ở > 6%.
- Lãi gộp sau chia/khách/tháng = 5.210.000 × 0,551 ≈ 2.870.710 đ
- CAC ≈ lãi gộp × payback = 2.870.710 × 1,9 ≈ 5.454.000 đ
- Với churn 5%: LTV = 2.870.710 ÷ 0,05 = 57.414.200 đ; LTV/CAC = 57.414.200 ÷ 5.454.000 ≈ 10,5 lần > 3 ✓
- Với churn 6%: LTV = 2.870.710 ÷ 0,06 = 47.845.167 đ; LTV/CAC ≈ 8,8 lần > 3, nhưng kịch bản xấu Day 24 (churn + giảm DT) cho LTV/CAC = 2,9 — sát giới hạn
- → Xanh ≤ 5%, Vàng 5,1–6%, Đỏ > 6%

### G2

Day 24: biên gộp cơ sở 68,9%, biên hoà vốn 44,7%, điều kiện mở rộng > 60%.
- (DT − chi phí AI − chia ĐT 20%) ÷ DT
- Với DT = 5.210.000, chi phí AI ≈ 1.052.350 (650 bài × 1.619), chia ĐT = 1.042.000:
  Biên = (5.210.000 − 1.052.350 − 1.042.000) ÷ 5.210.000 = 3.115.650 ÷ 5.210.000 ≈ 59,8%
- Hoà vốn ở 44,7% → dưới 50% là sát hoà vốn, không có đệm cho chi phí bất ngờ
- Xanh ≥ 60% (điều kiện mở rộng), Vàng 50–59% (đệm mỏng), Đỏ < 50% (sát hoà vốn)
