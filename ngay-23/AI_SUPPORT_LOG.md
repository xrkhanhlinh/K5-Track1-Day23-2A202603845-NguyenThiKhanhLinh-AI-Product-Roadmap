# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phân tích đề và dữ liệu đầu vào | Tóm tắt yêu cầu README, đề xuất cấu trúc đầu vào, KPI, giả thuyết và rủi ro; ngày 09/12/2026 | Nhóm xác định sản phẩm AgentTrace/PTNT-19 và phải ghi rõ số giả lập | Đối chiếu các file mẫu và rubric; giữ label SYN/TARGET; không dùng dữ liệu thật |
| Xây bộ đánh giá 1.000 trace | Đề xuất kịch bản 400 bình thường, 600 lỗi và các chỉ số giả lập | Nhóm đối chiếu mục tiêu và quyết định không coi kết quả là kết quả vận hành | Ghi rõ nguồn SYN-02/SYN-03 và độ tin cậy thấp |
| Viết 12 giả thuyết | Gợi ý 12 việc, chỉ số, ngưỡng và ngày kiểm chứng | Nhóm chọn 10 việc theo giới hạn đề bài; tự tin và sẵn sàng được đánh giá lại | Script chính thức dùng để kiểm điểm; số không có nguồn được gắn là ước lượng |
| Chấm ưu tiên RICE/AI | Gợi ý tham số Reach, Impact, Confidence, Effort và hệ số AI | Nhóm xem xét dữ liệu/safety/rủi ro; lựa chọn Tự làm/Mua/Chờ | Chạy tinh_diem.py --ghi và đối chiếu công thức chính thức |
| Thiết kế mức tự động và cổng | Gợi ý Mức 0–3, cổng G1–G3, cỡ mẫu và người xác nhận | Nhóm xác nhận vai trò người duyệt, sandbox và điều kiện dừng | Rà lại quy tắc 4 phần cổng và cỡ mẫu theo rubric |
| Tính chi phí và biên | Gợi ý tham số mục B và mô phỏng công thức chi phí | Nhóm xem lại doanh thu SYN-04 và ghi phần duyệt là ước lượng | Chạy script để điền bảng C, không gõ tay |
| Xây roadmap ba tầng | Phân loại Now/Next/Later và các ngày ra quyết định | Nhóm loại bỏ ngày giao khỏi Later và đặt điều kiện dừng | Soát theo RUBRIC và kiểm tra script |
| Rà soát và pre-mortem | Gợi ý mốc 30/60/90, sự kiện và 3 rủi ro lớn | Nhóm kết nối rủi ro với ô trong roadmap | Kiểm đủ 7 dòng rà soát và 3 lý do khám nghiệm trước |
| Soạn slide lãnh đạo | Gợi ý kết luận trước trong 5 ô | Nhóm xác nhận quyết định cần phê duyệt và câu trả lời hai câu hỏi | Rà số với bảng ba tầng và giữ ô 1 ≤ 60 chữ |
| Soát nộp bài | Gợi ý danh sách file và thao tác chạy script trên Windows | Nhóm kiểm tra link, thông tin README và tính toàn vẹn repo công khai | Chạy check_setup.py và kiem_nop_bai.py trước nộp |

**Cam kết sử dụng AI:** AI được dùng để hỗ trợ phân tích, soạn giả thuyết, tính toán và mô phỏng. Các quyết định cuối cùng do nhóm kiểm tra. Không dùng dữ liệu khách hàng thật, API key hoặc thông tin cá nhân trong repo công khai.
