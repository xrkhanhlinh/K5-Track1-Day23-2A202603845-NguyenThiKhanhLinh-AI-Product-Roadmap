# 4 · Lịch rà soát và khám nghiệm trước

## A · Lịch rà soát

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Trace completeness ≥ 99%, bộ đánh giá ≥ 200 mẫu, baseline thực tế có sẵn | Giữ Now; điều chỉnh schema hoặc mở rộng bộ test | PO + QA |
| Ngày 60 | 0 rò rỉ trên 200 ca, chi phí đo sai lệch ≤ 5%, biên ≥ 60% | Điều chỉnh nguồn lực; chậm hoặc dừng F03/F04 | PO + Tech Lead |
| Ngày 90 | Recall lỗi tool/vòng lặp ≥ 95%, precision ≥ 90%, G1 đủ 200 trace và 0 lỗi nghiêm trọng | Đi tiếp lên Mức 1; sửa; đổi hướng; dừng | Tech Lead + QA |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Precision/recall so sánh trước sau; sai lệch ≥ 10 điểm phần trăm hoặc 0 lỗi nghiêm trọng | Chặn triển khai; rollback model; chạy regression test | AI Engineer + QA |
| Giá mô hình thay đổi | Chi phí/trace > 400 đồng trong 7 ngày trên 1.000 trace | Giới hạn lượt AI; đổi model routing; dừng mở rộng | MLOps + PO |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | MTTR giảm < 10% sau 90 ngày trên 100 ca tương đương | Giữ; thay đổi phạm vi; đổi hướng vào chẩn đoán có bằng chứng | PO |
| Quy định mới hoặc hạn tuân hành | 0 rò rỉ dữ liệu; RBAC/audit log đạt; quyền tự động có phê duyệt | Tạm dừng cổng tiếp theo; khắc phục; xin rủi ro và luật từ chuyên gia | Phụ trách an toàn + Tech Lead |

## B · Khám nghiệm trước (ở nhà)

Giả định sau 12 tháng AgentTrace không đạt mục tiêu và roadmap thất bại.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Trace thiếu dữ liệu khiến completeness dưới 95% hoặc chẩn đoán không có bằng chứng | Điều kiện dừng | Dòng 8 tầng Bây giờ: nếu completeness dưới 95% trên 200 trace thì dừng nâng mức và sửa pipeline |
| 2 | Bộ đánh giá không độc lập hoặc hệ thống chỉ kiểm thử PTNT-19 nên recall không đại diện | Việc tầng Bây giờ | F02 trong danh sách việc và điều kiện cần của G1/G2: ≥ 200 mẫu độc lập trong ba tầng |
| 3 | AI tự sửa gây một lỗi nghiêm trọng hoặc chi phí vượt ngân sách, dẫn đến biên dưới 60% | Rủi ro theo dõi | Điều kiện dừng G3 và tầng Sau này: rollback 200/200, 0 lỗi nghiêm trọng, biên ≥ 60% |
