# AgentTrace — AI Product Roadmap 2027

## Kết luận
Duyệt 7,5 người-tháng cho Now để đạt trace completeness 99%, root cause 90% và ra quyết định G1 ngày 09/03/2027; chưa duyệt tự sửa trên hệ thống thật.

## Ba việc chính
- **Now:** chuẩn hóa trace và bộ đánh giá.
- **Tiếp theo:** chẩn đoán, cảnh báo và sandbox.
- **Sau này:** rollback và tự khắc phục nếu G3 đạt.

## Cần gì
7,5 người-tháng; 200–1.000 trace độc lập; sandbox; 300 đồng/trace mục tiêu; Tech Lead, QA, PO và phụ trách an toàn.

## Rủi ro lớn nhất
Một lỗi nghiêm trọng do AI tự sửa. Kiểm chứng sớm bằng sandbox, 200 rollback, approval và điều kiện dừng ngay lập tức.

## Khi nào xem lại
Ngày 30/60/90; G1 09/03/2027; thêm rà soát khi model, schema, giá AI hoặc quy định thay đổi.

## Quyết định cần lãnh đạo
- Tầng Now giao trong 08/01–09/03/2027.
- Tầng Tiếp theo ra quyết định 09/05–09/10/2027.
- Tầng Sau này chỉ xem xét khi vượt G3 và biên ≥ 60%.
- Nếu sai: dừng nâng mức, khóa tự sửa và hạ về Mức 1 hoặc 2.
