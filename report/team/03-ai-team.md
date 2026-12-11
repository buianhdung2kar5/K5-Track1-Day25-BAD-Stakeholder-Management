# Bài 3 · Thiết kế AI team

- **Giai đoạn dự án:** thử prototype trên cuộc họp mô phỏng, chưa dùng thật.
- **Kiến trúc: tập trung.** Nhu cầu phối hợp: prompt, màn duyệt và cách chấm phải sửa cùng nhau. Lợi ích: một nhóm, một bộ tiêu chí, quyết định nhanh. Hạn chế cần quản lý: dễ nghẽn vì ít người và xa người dùng, nên hẹn trưởng nhóm dùng thử mỗi 2 tuần.
- **Loại team: Stream-aligned**, vì một team lo trọn dòng giá trị của một sản phẩm. **Đầu ra sở hữu:** danh sách phân công được trưởng nhóm xác nhận trong 30 phút sau họp (mục tiêu thử). **Phạm vi trách nhiệm:** chất lượng bản nháp, màn duyệt, nhật ký lỗi, tạm dừng, đồng ý ghi âm.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    PM["AI PM · có<br>Phước Anh"] -->|tiêu chí, phạm vi| AI["AI/Fullstack · có<br>Anh Dũng"]
    EV["Evals/dữ liệu · thiếu"] -->|bộ ca có đáp án| AI
    SEC["Cố vấn dữ liệu · thiếu"] -->|điều kiện ghi âm| PM
    INT["Kỹ sư tích hợp · thiếu"] -->|ghi âm, hạ tầng| AI
    AI -->|bản nháp| U["Trưởng nhóm duyệt"]
    U -->|phản hồi| PM
```

| Vai trò | Hiện tại | Sau 6 tháng | Trách nhiệm |
| --- | --- | --- | --- |
| AI PM kiêm điều phối thử (Phước Anh) | Có | Cần, đã có | Phạm vi, tiêu chí, làm việc với người dùng |
| AI/Fullstack Engineer (Anh Dũng) | Có | Cần, đã có | Prompt, pipeline, màn duyệt |
| Evals/dữ liệu | Thiếu | Cần, còn thiếu | Bộ ca có đáp án, đo lỗi |
| Cố vấn bảo mật dữ liệu | Thiếu | Cần, còn thiếu | Đồng ý ghi âm, quyền xem, lưu trữ |
| Kỹ sư tích hợp/hạ tầng | Chưa cần | Cần, còn thiếu | Chuyển giọng nói thành chữ, triển khai |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Cách bổ sung | Vì sao ở thứ tự này |
| ---: | --- | --- | --- |
| 1 | Người phụ trách evals/dữ liệu | Tự tuyển | Mới có 5 đầu việc mẫu, cổng lên mức tự động tiếp theo cần 500 ca có đáp án |
| 2 | Cố vấn bảo mật dữ liệu | Hợp tác bán thời gian | Phải có quy tắc trước khi thu dữ liệu họp thật cho bộ ca |
| 3 | Kỹ sư tích hợp/hạ tầng | Thuê ngoài | Chỉ cần khi đã được phép dùng dữ liệu thật và bản nháp đạt cổng thử |
