# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 (kích hoạt tuần đầu) < 60% (đỏ)
- TRONG: 2 đợt trung tâm mới liên tiếp
- VÀ: mỗi đợt ≥ 3 trung tâm mới
- THÌ: Dừng ký thêm trung tâm mới; chuyển toàn bộ nhân sự sales sang hỗ trợ onboarding cho các TT chưa kích hoạt, gọi điện từng TT trong 48 giờ
- KHÔNG THÌ: Không ký thêm đối tác phân phối mới để tăng lượng leads — thêm leads khi onboarding chưa tốt chỉ tạo thêm TT thất vọng

## Luật 2 · L2 ⏹
- NẾU: L2 (chi phí AI/bài) > 2.100đ (đỏ)
- TRONG: 2 tuần liên tiếp
- THÌ: Dừng tính năng nhận xét chi tiết (tốn token nhất), chỉ giữ chấm điểm 4 tiêu chí; kiểm tra log top 10% bài tốn token nhất để tìm nguyên nhân
- KHÔNG THÌ: Không tăng giá gói giữa hợp đồng để bù chi phí — phá vỡ cam kết giá sẽ mất khách nhanh hơn mất tiền do chi phí AI

## Luật 3 · O1
- NẾU: O1 (bài chấm/TT/tuần) < 80 (đỏ)
- TRONG: 3 tuần liên tiếp
- VÀ: trên ≥ 5 trung tâm đang trả tiền
- THÌ: Gọi điện cho từng trung tâm dùng ít nhất (bottom 5) trong tuần tới, hỏi lý do giảm dùng và ghi lại nguyên nhân cụ thể
- KHÔNG THÌ: Không thêm tính năng mới (AI chấm nghe, AI chấm nói) để kéo usage — tính năng mới khi tính năng gốc không được dùng chỉ tăng chi phí

## Luật 4 · G1
- NẾU: G1 (churn) > 6% (đỏ)
- TRONG: 1 tháng
- VÀ: trên ≥ 10 trung tâm đang trả tiền
- THÌ: Đóng băng ngân sách marketing; chuyển ngân sách sang hỗ trợ 1-1 cho các TT còn lại, mỗi TT một buổi gọi video 30 phút trong 2 tuần tới
- KHÔNG THÌ: Không giảm giá gói để giữ khách sắp rời — giảm giá kéo biên gộp xuống và tạo tiền lệ xấu cho khách mới

## Luật 5 · G2
- NẾU: G2 (biên gộp sau chia) < 50% (đỏ)
- TRONG: 1 tháng
- THÌ: Cắt tính năng AI tốn token nhất (nhận xét chi tiết dài > 200 từ), giới hạn nhận xét ≤ 100 từ; đàm phán lại tỷ lệ chia với đối tác từ 20% xuống 15%
- KHÔNG THÌ: Không bù biên bằng cách cắt chi phí kiểm tra của người (600đ/bài) — bỏ kiểm tra sẽ giảm chất lượng chấm, tăng O3 (sửa lại), dẫn tới churn

## Guardrail

- Khi đẩy L1 (kích hoạt) lên bằng cách đơn giản hoá quy trình onboarding hoặc giảm ngưỡng kích hoạt, O3 (tỷ lệ sửa lại) không được vượt 25%; vượt thì thay đổi đó không tính là thắng vì TT kích hoạt nhưng chấm sai → mất niềm tin.
- Khi đẩy O1 (bài chấm) lên bằng cách khuyến khích TT chấm nhiều hơn, L2 (chi phí AI/bài) không được vượt 2.100đ; vượt thì biên gộp không đủ điều kiện mở rộng.
