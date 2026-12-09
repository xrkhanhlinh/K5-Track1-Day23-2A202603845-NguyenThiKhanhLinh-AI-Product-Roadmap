# 4 · Bảng Bây giờ / Tiếp theo / Sau này

## Bảng ba tầng

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | F02 Bộ đánh giá và F01 Chuẩn hóa trace | F07 Chẩn đoán nguyên nhân; F08 cảnh báo tự động | F11 Rollback tự động; F12 tự động khắc phục |
| 2. Giả thuyết | Ta tin rằng bộ trace chuẩn và bộ dữ liệu độc lập giúp cổng đo được; ta biết đúng khi completeness ≥ 99% và ít nhất 200 mẫu có nhãn | Ta tin rằng chẩn đoán có span và cảnh báo đúng ngưỡng giúp giảm MTTR; ta biết đúng khi root cause ≥ 90% và false positive ≤ 5% | Ta tin rằng rollback và sandbox giúp AI sửa an toàn; ta biết đúng khi 200/200 rollback, 0 lỗi nghiêm trọng và biên ≥ 60% |
| 3. Chỉ số và ngưỡng | Trace completeness ≥ 99%; 0 rò rỉ; recall lỗi tool và vòng lặp ≥ 95%; sai lệch chi phí ≤ 5% | Root cause accuracy ≥ 90%; precision ≥ 95%; false positive ≤ 5%; đề xuất qua test 95% | Rollback 200/200; 0 lỗi nghiêm trọng; MTTR giảm ≥ 50%; biên ≥ 60% |
| 4. Mức tự động | Từ Mức 0 gợi ý lên Mức 1 hỗ trợ có duyệt | Tiếp tục Mức 1–2; thử G2 trước khi đề xuất áp dụng | Chỉ xem xét Mức 3; Mức 4 chờ G3 |
| 5. Cổng đánh giá | G1: ≥ 200 trace, completeness/precision/recall/root cause đạt ngưỡng và Tech Lead + QA xác nhận | G2: ≥ 500 trace, ≥ 300 ca lỗi, precision/recall/root cause/bằng chứng đạt ngưỡng, PO + QA xác nhận | G3: 1.000 trace, 200 rollback, 0 lỗi nghiêm trọng, ổn định 60 ngày, biên ≥ 60%, PO + Tech Lead + an toàn xác nhận |
| 6. Điều kiện cần | Dữ liệu và bộ test thực tế; ingestion chuẩn; RBAC; dashboard; 7,5 người-tháng Now | Sandbox; audit log; quy trình approval; QA độc lập; bộ dữ liệu tái lập | Checkpoint rollback; giới hạn phạm vi; giám sát 60 ngày; người trực ca; chính sách dừng |
| 7. Căn cứ kinh tế | SYN-04: doanh thu 999 đồng/trace; chi phí mục tiêu 300 đồng/trace; biên mục tiêu 69,97%; ngưỡng tối thiểu 60% | Chỉ tiếp tục khi chi phí và biên đạt cổng G2; không dùng số giả lập để cam kết thương mại | Chỉ xem xét nếu chi phí ≤ 300 đồng/trace và biên ≥ 60% trong hai kỳ; kết quả G3 giả lập chưa đạt |
| 8. Điều kiện dừng | Nếu recall dưới 85% trên 200 ca lỗi đến ngày 09/03/2027 thì dừng phát hiện lỗi; nếu completeness dưới 95% trên 200 trace thì dừng nâng mức và sửa pipeline | Nếu false positive vượt 10% trong 7 ngày hoặc chẩn đoán dưới 80% trên 200 ca thì lùi về Mức 1 | Nếu rollback thất bại hoặc có 1 lỗi nghiêm trọng do AI tự sửa thì khóa F12 và hạ về Mức 2 hoặc 1 |

- Ngày giao của tầng Bây giờ: F02/F01 ngày 08/01/2027; F03/F04 ngày 07/02/2027; F05/F06 ngày 09/03/2027.
- Ngày ra quyết định của tầng Tiếp theo: F07 ngày 09/05/2027; F08 ngày 09/06/2027; F09 ngày 09/08/2027; F10 ngày 09/10/2027.
