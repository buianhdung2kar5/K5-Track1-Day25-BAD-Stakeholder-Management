# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- **Người / vai trò:** Trưởng nhóm đã dùng AI (nhóm *Quản lý chặt · thận trọng* trong [Bài 1](01-stakeholder.md)).
- **Mối lo chính:** AI gán sai người nhận việc hoặc sai hạn từ lời thoại họp. Tác động trực tiếp: trưởng nhóm vẫn phải rà soát lại toàn bộ danh sách (không giảm được công việc), và nếu để lọt phân công sai sẽ gây giao nhầm việc, trễ hạn và ảnh hưởng uy tín điều hành nhóm của họ.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Chạy thử trợ lý phân công 4 tuần, **AI soạn nháp, trưởng nhóm duyệt**: AI liệt kê ai làm gì, hạn khi nào kèm câu gốc, đánh dấu dòng mơ hồ; trưởng nhóm xác nhận trong 30 phút sau họp.
- **Lý do:** bớt tổng hợp thủ công mà AI không tự gửi việc; câu gốc giúp đối chiếu nhanh; gặp gán nhầm nghiêm trọng thì dừng ngay.
- **Bằng chứng:** mới thử trên 5 đầu việc mẫu mô phỏng, chưa đo trên họp thật. Trong 4 tuần sẽ đo: tỷ lệ việc đúng người và hạn không cần sửa, số phút duyệt so với cách cũ, số lỗi bỏ sót hoặc biến đề xuất thành cam kết.
- **Việc cần quyết định:** trưởng nhóm đã dùng AI đồng ý chạy thử ở nhóm mình và chốt tiêu chí "gán đúng", điều kiện tạm dừng **trước lượt thử đầu (Tuần 1)**.

**Phản biện có khả năng gặp:** "Nếu AI hiểu nhầm lời trao đổi thành cam kết hoặc gán sai người nhận và hạn, tôi vẫn phải đọc lại toàn bộ thì dùng AI để làm gì?"

**Câu trả lời:** Trước lượt thử đầu, AI PM (Phước Anh) sẽ cùng trưởng nhóm định nghĩa rõ tiêu chí phân biệt *đề xuất* và *cam kết đã chốt* rồi chấm thử ngay trên 5 đầu việc mẫu. Khi chạy thử, giao diện duyệt hiển thị câu thoại gốc cạnh từng dòng và tự gắn cờ cảnh báo cho câu chưa rõ người hoặc hạn để trưởng nhóm chỉ tập trung rà các dòng bị đánh dấu; AI không có quyền tự gửi. Nếu sau 2 tuần thử thời gian duyệt không ngắn hơn cách làm cũ hoặc phát sinh lỗi gán nhầm nghiêm trọng, team tạm dừng hệ thống ngay để rà soát prompt và tiêu chí.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: hỏi ý kiến trước · I: thông báo sau. Mỗi dòng đúng một A (là người, không phải AI) và ít nhất một R.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi thử, tiêu chí "gán đúng" và quy tắc đồng ý ghi âm | Phước Anh (AI PM) | Anh Dũng (Trưởng nhóm lab) | Trưởng nhóm đã dùng AI, Phụ trách bảo mật dữ liệu | Quản lý cấp trên, Thành viên nhận việc |
| Xây prompt, pipeline trích xuất, màn duyệt gắn câu gốc và nhật ký lỗi | Anh Dũng (AI/Fullstack) | Phước Anh (AI PM) | Trưởng nhóm đã dùng AI | IT/hạ tầng |
| Chạy thử trên cuộc họp được duyệt, đo lỗi và tổng hợp thời gian duyệt | Phước Anh (AI PM), Anh Dũng (AI/Fullstack) | Phước Anh (AI PM) | Trưởng nhóm tổng hợp thủ công, Thành viên nhận việc | Quản lý cấp trên |
| Chuẩn bị hồ sơ kết quả thử và yêu cầu kết nối cho giai đoạn dùng thật | Phước Anh (AI PM) | Anh Dũng (Trưởng nhóm lab) | Phụ trách bảo mật dữ liệu, IT/hạ tầng | Quản lý cấp trên |
| **Tạm dừng hệ thống** khi có lỗi gán nhầm nghiêm trọng hoặc vi phạm đồng ý ghi âm | Anh Dũng (AI/Fullstack) | Phước Anh (AI PM) | Phụ trách bảo mật dữ liệu | Trưởng nhóm đã dùng AI, Trưởng nhóm tổng hợp thủ công, Quản lý cấp trên |
| **Xin quyết định dùng chính thức** (duyệt triển khai chính thức sau pilot) | Phước Anh (AI PM) | Quản lý cấp trên\* | Trưởng nhóm đã dùng AI, Phụ trách bảo mật dữ liệu, IT/hạ tầng | Anh Dũng (AI/Fullstack), Thành viên nhận việc |

*\*Lưu ý phân quyền:* Trưởng nhóm đã dùng AI là người quyết định phạm vi chạy thử 4 tuần ở nhóm của họ (như nêu trong Pitch). Ở dòng **Xin quyết định dùng chính thức**, AI PM chuẩn bị hồ sơ, còn **Quản lý cấp trên** là A theo thẩm quyền duyệt triển khai rộng — nhóm cần xác nhận lại vai trò A này với Quản lý cấp trên trước khi bắt đầu pilot.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
