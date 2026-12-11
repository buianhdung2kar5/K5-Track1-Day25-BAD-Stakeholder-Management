# Bài 4 · Team Health & Growth Plan (30 ngày)

Điểm từng người: [phiếu điểm](../working/04-diem-ca-nhan.md).

## Hiện trạng

| Khía cạnh | Trung bình | Thấp – cao | Ghi chú |
| --- | ---: | --- | --- |
| Chất lượng AI | 2,5 | 2–3 | Mới có 5 đầu việc mẫu mô phỏng, chưa đo trên họp thật |
| Tiến độ | 3,0 | 3–3 | Có prototype, còn vướng quy tắc đồng ý ghi âm |
| Tinh thần team | 4,0 | 4–4 | Phân việc rõ, áp lực vì thiếu người làm evals |
| Tốc độ ra sản phẩm | 3,5 | 2–5 | Sửa nhanh nhưng bản sửa chưa tới tay người dùng thật |

**Lệch nhiều nhất:** Tốc độ ra sản phẩm (chênh 3 điểm). AI/Fullstack nhìn tốc độ sửa trên bản mô phỏng, AI PM nhìn tốc độ tới tay trưởng nhóm thật. **Rút ra:** chỉ tính là xong khi trưởng nhóm dùng thử được bản sửa.

## Kế hoạch 30 ngày

| Cần cải thiện | Việc làm | Phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| 1. Thiếu dữ liệu đánh giá | Chốt tiêu chí "gán đúng", gom ca có đáp án (dùng lời thoại mô phỏng khi chưa được ghi âm), ghi nhật ký lỗi | Phước Anh (ca), Anh Dũng (nhật ký) | Tiêu chí được trưởng nhóm xác nhận, có ≥ 50 ca kèm tỷ lệ lỗi |
| 2. Chưa có quy tắc bảo mật | Viết 1 trang đồng ý ghi âm, quyền xem, điều kiện tạm dừng | Phước Anh | Phụ trách bảo mật xác nhận trước lượt ghi âm đầu tiên |
| 3. Bản sửa chậm tới người dùng | Thử với trưởng nhóm ở Tuần 2 và Tuần 4 | Anh Dũng (màn duyệt), Phước Anh (điều phối) | Đủ 2 phiên; báo cáo 1 trang cho quản lý vào Ngày 30 |

## Năng lực và hỗ trợ

- **Năng lực cần nâng:** AI PM (Phước Anh), trục **Governance**, từ **L1** hướng tới **L2**: tự viết quy tắc ghi âm, quyền xem và quy trình tạm dừng, rồi rà cùng phụ trách bảo mật.
- **Vị trí cần hỗ trợ:** người phụ trách evals/dữ liệu (vị trí số 1 ở [Bài 3](03-ai-team.md)), vì đo lỗi cần người độc lập với người viết prompt và cần xây tới 500 ca.
