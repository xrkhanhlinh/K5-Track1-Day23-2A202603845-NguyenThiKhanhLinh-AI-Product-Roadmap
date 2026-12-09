# 3 · Các mức tự động và cổng đánh giá

> Mức tự động được phân biệt bằng vai trò của con người, không theo độ "thông minh" của mô hình.

## A · Bốn mức tự động của sản phẩm

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Thu thập trace, soạn timeline, đề xuất khả năng lỗi | Đọc bằng chứng, xác định nguyên nhân và xử lý mọi việc | Không cần: điểm xuất phát | Dữ liệu trace sạch; log span; phân loại dữ liệu nhạy cảm; người vận hành quyết định | 100% | Người vận hành |
| Mức 1 · Hỗ trợ có duyệt | Tự phân loại bất thường và gợi ý nguyên nhân có trích dẫn span | Duyệt mọi kết luận trước khi dùng; xác minh mẫu ngoài luồng | Cỡ mẫu 200 ca trace; Precision ≥ 90%, recall ≥ 90%, trace completeness ≥ 99%; Tech Lead + QA xác nhận | Bộ đề độc lập từ 200 ca; dashboard và hàng chờ duyệt; 0 rò rỉ test; người trực ca duyệt | 100% | Tech Lead + QA |
| Mức 2 · Tự động một phần | Tự phát hiện và chẩn đoán phần lớn ca; chuyển ca không chắc sang người; soạn phương án | Duyệt phương án trước khi thay đổi hệ thống; kiểm tra ngẫu nhiên | Cỡ mẫu 500 ca trace, trong đó ≥ 300 ca lỗi; Precision ≥ 95%, recall ≥ 95%, root cause accuracy ≥ 90%, bằng chứng span ≥ 98%, rollback 100/100; PO + QA xác nhận | Bộ dữ liệu độc lập ≥ 500 trace; sandbox và audit log; approval; QA kiểm tra ngẫu nhiên | 50% | PO + QA |
| Mức 3 · Tự động có giám sát | Đề xuất và thử nghiệm phương án trong sandbox; tự remediate chỉ khi vượt cổng G3 | Theo dõi KPI, xử lý ngoại lệ, có quyền dừng và rollback | Cỡ mẫu 1.000 ca trace; Precision ≥ 95%, recall ≥ 95%, root cause accuracy ≥ 95%, vượt kiểm thử ≥ 99%, rollback 200/200, 0 lỗi nghiêm trọng trong 60 ngày và biên ≥ 60%; PO + Tech Lead + phụ trách an toàn xác nhận | Đường lùi mức; sandbox độc lập; giám sát liên tục; RBAC; người chịu trách nhiệm trực ca | 10% | PO + Tech Lead + phụ trách an toàn |

## B · Số đầu vào để tính chi phí mỗi việc

- Chi phí mô hình mỗi việc: 70
- Chi phí hạ tầng, công cụ khác mỗi việc: 20
- Số phút mỗi lần duyệt: 10
- Chi phí một giờ của người duyệt: 300
- Doanh thu hoặc giá trị mỗi việc: 999
- Nguồn các số trên: ước lượng của nhóm phục vụ Lab; SYN-04 cho doanh thu 999 đồng/trace và chi phí mục tiêu 300 đồng/trace, phần duyệt là giả định chưa xác minh.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 140 | 86% |
| Mức 1 | 100% | 140 | 86% |
| Mức 2 | 50% | 115 | 88% |
| Mức 3 | 10% | 95 | 90% |

- Kết luận từ bảng C: Mức 0–3 cần giữ biên tối thiểu 60%; khi script tính, mức đạt ngưỡng mới được xem là đích an toàn, nhưng G3 vẫn là điều kiện bắt buộc trước tự khắc phục.
