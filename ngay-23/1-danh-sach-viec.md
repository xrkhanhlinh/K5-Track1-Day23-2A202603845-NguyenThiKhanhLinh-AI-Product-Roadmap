# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Các số và ngày dưới đây là kế hoạch Lab giả lập. Mọi số chưa có nguồn thực tế đều được ghi là ước lượng.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Chuẩn hóa trace, cho Backend và AI Engineer | Giảm trace thiếu dữ liệu | Ta tin rằng chuẩn hóa schema và bắt buộc span bắt buộc sẽ làm giảm trace thiếu dữ liệu cho AI Engineer | Trace completeness ≥ 99% trước ngày 08/01/2027 |
| 2 | Xây bộ đánh giá AI, cho QA và AI Engineer | Tái lập kết quả phát hiện và chẩn đoán | Ta tin rằng bộ đánh giá độc lập có nhãn sẽ giúp QA tái lập kết quả phát hiện lỗi cho mỗi phiên bản AgentTrace | Số mẫu có nhãn ≥ 200 trước ngày 08/01/2027 |
| 3 | Bảo mật và phân quyền, cho Tech Lead và người vận hành | Giảm rò rỉ dữ liệu và thao tác ngoài phạm vi | Ta tin rằng redaction, RBAC và audit log sẽ giúp hạn chế truy cập không hợp lệ cho người vận hành | 0 sự cố rò rỉ trên 200 ca test trước ngày 07/02/2027 |
| 4 | Giám sát chi phí AI, cho MLOps | Kiểm soát chi phí từng trace | Ta tin rằng đo model và hạ tầng theo span sẽ giúp MLOps phát hiện lệch ngân sách sớm | Sai lệch đo chi phí ≤ 5% trước ngày 07/02/2027 |
| 5 | Phát hiện lỗi tool, cho AI Engineer và QA | Phát hiện sớm lỗi gọi công cụ | Ta tin rằng phân tích trạng thái span sẽ giúp AI Engineer phát hiện lỗi tool sớm và chính xác hơn | Recall lỗi tool ≥ 95% trước ngày 09/03/2027 |
| 6 | Phát hiện vòng lặp, cho AI Engineer | Giảm retry và vòng lặp lãng phí | Ta tin rằng phân tích chuỗi thực thi đa Agent sẽ giúp phát hiện vòng lặp cho AI Engineer | Recall vòng lặp ≥ 95% trước ngày 09/03/2027 |
| 7 | Chẩn đoán nguyên nhân, cho Tech Lead và AI Engineer | Xác định nguyên nhân có bằng chứng span | Ta tin rằng AI phân tích trace kèm trích dẫn span sẽ giúp Tech Lead chẩn đoán đúng nguyên nhân | Root cause accuracy ≥ 90% trước ngày 09/05/2027 |
| 8 | Cảnh báo tự động, cho QA và MLOps | Giảm cảnh báo sai | Ta tin rằng phân loại mức độ lỗi theo ngưỡng ổn định sẽ giúp MLOps giảm cảnh báo sai | False positive rate ≤ 5% trước ngày 09/06/2027 |
| 9 | Đề xuất sửa lỗi, cho Developer và người duyệt | Rút ngắn thời gian gỡ lỗi | Ta tin rằng đề xuất khắc phục kèm bằng chứng và tác động sẽ giúp Developer giảm MTTR | MTTR giảm ≥ 30% trước ngày 09/08/2027 |
| 10 | Kiểm thử sandbox, cho QA | Giảm lỗi hồi quy trước khi áp dụng | Ta tin rằng chạy phương án sửa trong sandbox độc lập sẽ giúp QA loại phương án có rủi ro cao | ≥ 95% phương án vượt test trước ngày 09/10/2027 |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột Điểm và Hạng để trống; script sẽ điền. Chọn đúng một trong: Tự làm, Mua, Chờ, Không làm.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,5 | 1 | 0,9 | 0,9 | 0,1 | 9,03 | 4 | Tự làm | F01 là nền tảng dữ liệu; schema trace là nội dung riêng, chưa có bằng chứng thực tế nên tự tin 0,5 |
| 2 | 5 | 4 | 0,8 | 1 | 0,9 | 0,9 | 0,3 | 12,92 | 1 | Tự làm | F02 đứng đầu vì QA và mục tiêu tái lập phụ thuộc dữ liệu riêng; bộ test hiện chỉ là SYN-02 nên tự tin vừa |
| 3 | 5 | 4 | 0,8 | 1,5 | 0,9 | 1 | 0,1 | 9,88 | 3 | Tự làm | F03 là bắt buộc trước quyền tự động; tuân thủ sản phẩm là dữ liệu và quy trình riêng |
| 4 | 5 | 3 | 0,8 | 1 | 0,9 | 0,9 | 0,2 | 10,26 | 2 | Mua | F04 có nhiều tính năng chung telemetry; mua/sử dụng công cụ hiện có nếu đạt sai lệch đo ≤ 5% |
| 5 | 5 | 4 | 0,5 | 1,5 | 0,8 | 0,9 | 0,2 | 5,55 | 7 | Tự làm | F05 là năng lực cốt lõi gắn span và workflow riêng; chưa có test thực tế nên tự tin 0,5 |
| 6 | 5 | 3 | 0,5 | 1 | 0,8 | 0,9 | 0,2 | 6,24 | 6 | Tự làm | F06 giảm retry lãng phí, dựa trên chuỗi Agent riêng và cổng recall ≥ 95% |
| 7 | 5 | 4 | 0,5 | 2 | 0,7 | 0,8 | 0,3 | 3,72 | 8 | Tự làm | F07 tạo khác biệt bằng chẩn đoán có bằng chứng; dữ liệu đánh giá chưa được xác minh nên tự tin 0,5 |
| 8 | 5 | 3 | 0,8 | 1,5 | 0,8 | 0,9 | 0,2 | 6,66 | 5 | Mua | F08 có thể tích hợp dịch vụ cảnh báo chung nếu false positive ≤ 5%; không tự làm phần chung |
| 9 | 4 | 4 | 0,5 | 2 | 0,6 | 0,7 | 0,3 | 2,81 | 9 | Tự làm | F09 phụ thuộc ngữ cảnh hệ thống và là năng lực riêng; chỉ triển khai trong sandbox cho đến khi G2 đạt |
| 10 | 4 | 3 | 0,5 | 2 | 0,6 | 0,8 | 0,2 | 2,30 | 10 | Tự làm | F10 là công đoạn cần kiểm soát trước mọi thay đổi; cần sandbox độc lập và người phê duyệt |

- Vì sao việc hạng 1 đứng đầu: Bộ đánh giá có độ phủ cao, tác động trực tiếp đến mọi cổng mức và giúp nhóm không lẫn lộ trình giả định với kết quả thực nghiệm; sẵn sàng đánh giá vẫn cần tăng thêm bằng dữ liệu độc lập.
