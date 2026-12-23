# Q2 – Lọc bệnh nhân có chẩn đoán đang theo dõi

Q2 kết hợp `conditions`, `encounters` và `patients` để tìm các lần khám ngoại trú có chẩn đoán chưa kết thúc và có mã lý do khám.

## Cấu trúc

`postgres/` và `mysql/` chứa `baseline.sql`, `rewrite.sql` và các cặp setup/teardown cho chỉ mục, thống kê và phương án kết hợp.

## Thứ tự chạy thực nghiệm

Thực hiện riêng trong `postgres/` và `mysql/`. Mỗi dòng dưới đây là một phương án đo độc lập.

| Phương án | Thứ tự chạy |
| --- | --- |
| Baseline | `baseline.sql` |
| Viết lại | `rewrite.sql` |
| Chỉ mục | `index_setup.sql` → `baseline.sql` → `rewrite.sql` → `index_teardown.sql` |
| Thống kê | `stats_setup.sql` → `baseline.sql` → `stats_teardown.sql` |
| Kết hợp | `combined_setup.sql` → `rewrite.sql` → `combined_teardown.sql` |

Ở bước chỉ mục, ghi riêng kết quả cho SQL gốc và SQL viết lại. Kiểm tra kết quả hai truy vấn tương đương trước khi so sánh thời gian. Chạy teardown sau khi ghi kết quả của từng phương án.
