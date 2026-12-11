# Bài 4 · Team Health & Growth Plan

> Kế hoạch 1 trang cho 30 ngày tới. *Cơ sở:* tổng hợp từ [phiếu điểm cá nhân](../working/04-diem-ca-nhan.md) của Bùi Phước Anh (AI PM) và điểm tạm đề xuất của Bùi Anh Dũng (AI/Fullstack) để hai thành viên đối chiếu, xác nhận tại Điểm chờ 2.

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng quan sát |
| --- | ---: | --- | --- |
| Chất lượng AI | 2,5 | 2–3 | Mới thử trên 5 đầu việc mẫu từ cuộc họp mô phỏng; chưa có bộ ca có đáp án và chưa có số đo tỷ lệ gán sai người/hạn trên họp thật. |
| Tiến độ | 3,0 | 3–3 | Đã hoàn thành prototype mô phỏng và bộ phân tích stakeholder/kiến trúc, nhưng còn vướng khâu chốt quy tắc đồng ý ghi âm để bắt đầu pilot. |
| Tinh thần team | 4,0 | 4–4 | Team 2 người phân việc rõ ràng, trao đổi thẳng thắn về các giả định chưa xác minh; áp lực chính là phải kiêm nhiệm thiếu vai trò evals/dữ liệu. |
| Tốc độ ra sản phẩm | 3,0 | 2–4 | Sửa prompt và màn duyệt trên bản mô phỏng rất nhanh, nhưng bản sửa chưa đến được tay trưởng nhóm thật do chưa có lịch thử định kỳ và cổng bảo mật. |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Lệch lớn nhất ở **Tốc độ ra sản phẩm (2–4, chênh 2 điểm)**. Nguyên nhân là hai vai trò dùng hai thước đo khác nhau: AI/Fullstack đo tốc độ *sửa xong trên bản mô phỏng* (4 điểm), còn AI PM đo tốc độ *đưa bản sửa tới trưởng nhóm thật dùng thử* (2 điểm). **Điều rút ra:** nhóm cần thống nhất một định nghĩa hoàn thành chung gắn với lượt thử của người dùng (trưởng nhóm duyệt được bản nháp trong 30 phút sau họp) và gắn lịch dùng thử định kỳ 2 tuần/lần (khớp với hạn chế đã chỉ ra ở [Bài 3](03-ai-team.md)).

## Kế hoạch 30 ngày

| 3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| 1. Thiếu dữ liệu đánh giá thật để kiểm chứng chất lượng AI | Cùng Trưởng nhóm đã dùng AI chốt tiêu chí "gán đúng" trên 5 đầu việc mẫu; mở rộng nhật ký lỗi và gom ít nhất 50 ca có đáp án từ các cuộc họp được phép thử để làm nền hướng tới cổng 500 ca. | Bùi Phước Anh (chốt tiêu chí, gom ca) & Bùi Anh Dũng (gắn nhật ký lỗi) | Có tài liệu tiêu chí "gán đúng" được trưởng nhóm xác nhận và bảng nhật ký ≥ 50 ca có đáp án kèm tỷ lệ lỗi gán người/hạn. |
| 2. Chưa có quy tắc bảo mật để thử trên họp thật | Soạn và gửi Phụ trách bảo mật dữ liệu 1 trang quy tắc đồng ý ghi âm, quyền xem và điều kiện tạm dừng hệ thống; hoàn thiện thông báo xin đồng ý trước họp. | Bùi Phước Anh (AI PM) | Có văn bản quy tắc đồng ý ghi âm & phân quyền được Phụ trách bảo mật dữ liệu xác nhận trước lượt ghi âm họp thật đầu tiên. |
| 3. Thước đo tốc độ ra sản phẩm lệch giữa kỹ thuật và người dùng | Thiết lập nhịp thử nghiệm 2 tuần/lần (Tuần 2 và Tuần 4) với Trưởng nhóm tổng hợp thủ công và Trưởng nhóm đã dùng AI; đo thời gian duyệt và số dòng cần sửa sau mỗi lượt. | Bùi Anh Dũng (cập nhật màn duyệt) & Bùi Phước Anh (điều phối thử) | Hoàn thành đủ 2 phiên thử định kỳ, có báo cáo 1 trang gửi Quản lý cấp trên vào Ngày 30 (khớp [Bài 1](01-stakeholder.md)) kèm số phút duyệt và số dòng phải sửa. |

## Năng lực cần nâng và vị trí cần hỗ trợ

- **Một năng lực cần nâng cho một vai trò:** **AI PM kiêm điều phối thử (Bùi Phước Anh)** — trục **Governance**, hiện tại ở mức **L1 (AI Literate)**, mục tiêu hướng tới **L2 (AI Practitioner)**. Hoạt động phát triển trong 30 ngày: trực tiếp xây dựng quy tắc đồng ý ghi âm, ma trận quyền xem dữ liệu, quy trình tạm dừng hệ thống và cơ chế kiểm soát trích dẫn câu gốc cho pilot 4 tuần, sau đó rà soát chuẩn hóa cùng Phụ trách bảo mật dữ liệu.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Người phụ trách evals/dữ liệu** (tự tuyển, khớp vị trí ưu tiên số 1 trong [Bài 3](03-ai-team.md)). **Lý do:** team hiện chỉ có 2 người kiêm nhiệm và mới có 5 đầu việc mẫu; để đo lỗi gán sai người/hạn khách quan (độc lập với người viết prompt) và xây đủ 500 ca có đáp án làm cổng lên mức tự động tiếp theo, cần một người chuyên trách dữ liệu và đánh giá.
