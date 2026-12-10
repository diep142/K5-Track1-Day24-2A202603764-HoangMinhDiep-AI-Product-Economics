# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

<!-- Câu đầu tiên: quyết định + giá bán + 1 lý do bằng số. Ví dụ dạng câu: "Đề xuất [Làm / Thử nghiệm nhỏ … / Dừng], giá [số và cách tính tiền], vì [một con số chính]." Thử nghiệm nhỏ thì ghi quy mô và thời hạn. -->

Đề xuất **Thử nghiệm nhỏ với 10 trung tâm trong 3 tháng**, giá **3,9 triệu đồng/tháng gồm 600 bài**, vì NPV cơ sở đạt **+3.513 triệu đồng**.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đồng/bài | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 tháng | Sheet 4, D12 |
| NPV 24 tháng | 3.513 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.234 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 17 | Sheet 5, D47 |

## Slide 3 · Rủi ro

<!-- Biến nguy hiểm nhất (sheet 5, B66) và vì sao nó dễ thay đổi; luật xử lý NẾU – TRONG – THÌ – KHÔNG THÌ (sheet 7, câu 4); mức cảnh báo bạn sẽ theo dõi. -->

- **Rủi ro:** Doanh thu bình quân giảm 20% khiến NPV mất 2.906 triệu đồng, chỉ còn 607 triệu. Biến này dễ bị ảnh hưởng vì 25% khách dùng nhiều đóng góp khoảng 55% doanh thu; nếu trung tâm lớn rời đi, doanh thu có thể hụt đáng kể.
- **Luật xử lý:** NẾU doanh thu bình quân sau chia đối tác xuống dưới 3,95 triệu đồng/trung tâm/tháng TRONG 2 tháng liên tiếp, tính trên ít nhất 10 trung tâm, THÌ dừng mở rộng và điều chỉnh gói giá; KHÔNG THÌ không hạ giá gói cơ bản để thu hút thêm khách.
- **Theo dõi:** Nhóm tài chính kiểm tra hằng tuần doanh thu sau chia đối tác (hiện 5,21 triệu; ngưỡng hòa vốn 3,95 triệu đồng/khách/tháng), biên gộp (44,7%), CAC (16,45 triệu đồng) và tỷ lệ chia đối tác (39,3%). Chạm ngưỡng hòa vốn là mức **nguy**; tiến gần ngưỡng là **đáng lo**.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
