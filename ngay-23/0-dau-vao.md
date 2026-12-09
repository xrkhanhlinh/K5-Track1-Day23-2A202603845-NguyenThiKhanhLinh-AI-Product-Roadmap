# 0 · Đầu vào, mục tiêu và chỉ số

> Số liệu dưới đây được ghi là giả lập hoặc ước lượng để kiểm thử Lab 23, không phải kết quả vận hành thực tế.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | SYN-04: dữ liệu kinh tế giả lập, 999.000 đồng/tháng, chi phí 500 đồng/trace | Chưa xác minh CS9 gốc; dùng giả lập để test; IN02 tại 23/12/2026 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Chưa | AIP-18: mô tả AgentTrace Tracing; PTNT-19 là ứng dụng kiểm chứng | Đối chiếu PRD, phạm vi và người dùng; IN01 tại 16/12/2026 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | SYN-02/SYN-03: bộ 1.000 trace và kết quả baseline giả lập | Xây bộ đánh giá độc lập và báo cáo baseline; IN03 tại 08/01/2027 |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | SYN-02: 1.000 trace, 600 ca lỗi, 400 ca bình thường | Chuẩn hóa schema và tạo bộ đề ít nhất 200 mẫu; IN03 tại 08/01/2027 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | SYN-08: phương án đề xuất mã hóa, redaction, RBAC, audit log | Xin phê duyệt checklist an toàn; IN04 tại 23/12/2026 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | TARGET-01: KPI mục tiêu 12 tháng và mốc 30/60/90 ngày | Thiết lập dashboard, quy tắc STOP và lịch rà soát; IN05 tại 16/12/2026 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Tỷ lệ sự cố được chẩn đoán đúng, có bằng chứng hợp lệ và trong ngân sách — phần trăm sự cố, đo hằng quý.
- Chỉ số đầu vào 1: Trace completeness — phần trăm trace đủ dữ liệu, đo hằng ngày; baseline giả lập 85%, mục tiêu 99%.
- Chỉ số đầu vào 2: Root cause accuracy — phần trăm sự cố xác định đúng nguyên nhân có bằng chứng, đo theo từng mốc; baseline 65%, mục tiêu 90%.
- Chỉ số đầu vào 3: Chi phí xử lý AI — đồng mỗi trace, đo hằng tháng; baseline 500 đồng, mục tiêu 300 đồng.

## C · Số liệu vận hành giả lập

- Khách hàng sử dụng: 20 doanh nghiệp; nguồn SYN-01, độ tin cậy thấp.
- Người dùng: 100 người; dự án Multi-Agent: 30; AI Agent giám sát: 150.
- Trace mỗi tháng: 20.000; trace có lỗi: 2.000 (10%); span trung bình: 12; tổng span/tháng: 240.000.
- CSAT: 3,8/5; tỷ lệ giữ chân: 90%/tháng.

## D · Đánh giá AI hiện trạng

Bộ AgentTrace Synthetic Evaluation Dataset v1.0 gồm 1.000 trace: 400 bình thường và 600 lỗi có chủ đích. Kết quả baseline giả lập:

| Chỉ số | Giá trị |
|---|---:|
| Accuracy | 79,00% |
| Precision | 88,24% |
| Recall | 75,00% |
| F1-score | 81,08% |
| Root cause accuracy | 65% |
| Chẩn đoán có bằng chứng | 60% |
| MTTR | 60 phút |
| Chi phí/trace | 500 đồng |

Nguồn: SYN-02 và SYN-03. Đây là dữ liệu giả lập tăng tỷ lệ lỗi để kiểm thử phương pháp, không phải hiệu quả vận hành thực tế.

## E · Kinh tế giả lập — CS9

| Chỉ số | Hiện trạng | Mục tiêu 12 tháng |
|---|---:|---:|
| Khách hàng trả phí | 20 | 60 |
| Giá thuê bao/tháng | 999.000 đ | 999.000 đ |
| Trace/khách hàng/tháng | 1.000 | 1.000 |
| Doanh thu/trace | 999 đ | 999 đ |
| Chi phí/trace | 500 đ | 300 đ |
| Doanh thu tháng | 19.980.000 đ | 59.940.000 đ |
| Chi phí biến đổi/tháng | 10.000.000 đ | 18.000.000 đ |
| Biên đóng góp | 49,95% | 69,97% |
| Chi phí cố định/tháng | 5.000.000 đ | 5.000.000 đ |
| Kết quả sau chi phí cố định | 4.980.000 đ | 36.940.000 đ |

Nguồn: SYN-04. Biên đóng góp tối thiểu để mở rộng thương mại: 60%. Công thức: `(Doanh thu − Chi phí biến đổi) ÷ Doanh thu × 100%`.

## F · Tuân thủ và nguồn lực

- Bảo mật: mã hóa truyền/lưu trữ, che API key/token/mật khẩu, RBAC theo dự án và vai trò.
- Trace: lưu mặc định 30 ngày hoặc theo cấu hình; nhật ký 100% thay đổi; không chứa dữ liệu khách hàng thật.
- Quyền tự động: chưa tự sửa hệ thống thật; chỉ mở sau cổng đạt và người chịu trách nhiệm phê duyệt; có rollback bắt buộc.
- Nguồn lực: nhóm 5 người, tổng 2,5 người-tháng/tháng. 90 ngày đầu có 7,5 người-tháng, gồm 7 người-tháng phát triển và 0,5 người-tháng xác minh đầu vào.
