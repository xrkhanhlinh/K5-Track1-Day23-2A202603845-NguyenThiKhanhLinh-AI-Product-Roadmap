# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Duyệt 7,5 người-tháng cho Now để đạt trace completeness 99%, root cause 90% và ra quyết định G1 ngày 09/03/2027; chưa duyệt tự sửa trên hệ thống thật. |
| 2. Ba việc chính | Now: chuẩn hóa trace và bộ đánh giá · Tiếp theo: chẩn đoán, cảnh báo và sandbox · Sau này: rollback và tự khắc phục nếu G3 đạt. |
| 3. Cần gì | 7,5 người-tháng; 200–1.000 trace độc lập; sandbox; 300 đồng/trace mục tiêu; Tech Lead, QA, PO và phụ trách an toàn. |
| 4. Rủi ro lớn nhất | Một lỗi nghiêm trọng do AI tự sửa. Kiểm chứng sớm bằng sandbox, 200 rollback, approval và điều kiện dừng ngay lập tức. |
| 5. Khi nào xem lại | Ngày 30/60/90; G1 09/03/2027; thêm rà soát khi model, schema, giá AI hoặc quy định thay đổi. |

## B · Slide

- Link hoặc file slide: [Slide AgentTrace](slide-lanh-dao.md)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Now giao trong 08/01–09/03/2027. Tiếp theo có ngày ra quyết định 09/05–09/10/2027. Tầng Sau này chỉ xem xét khi đủ dữ liệu, vượt G3 và có biên ≥ 60%. |
| Nếu sai thì sao? | Dừng nâng mức nếu completeness < 95% hoặc recall < 85%; khóa tự sửa khi có lỗi nghiêm trọng hay rollback thất bại; hạ về Mức 1 hoặc 2 tùy quy mô. |
