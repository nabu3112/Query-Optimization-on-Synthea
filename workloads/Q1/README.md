# Q1 – Tra cứu lịch sử khám

Q1 tra cứu lịch sử khám, chẩn đoán và xét nghiệm theo thời gian và loại hình khám.

## Cấu trúc

Thư mục `postgres/` và `mysql/` chứa SQL tương ứng cho từng hệ quản trị. `baseline.sql` là truy vấn cơ sở, `rewrite.sql` là truy vấn viết lại. Các cặp `index_*`, `stats_*` và `combined_*` dùng để thiết lập và gỡ chỉ mục, thống kê hoặc tổ hợp kỹ thuật.

## Thứ tự chạy thực nghiệm

Thực hiện riêng trong `postgres/` và `mysql/`. Mỗi dòng dưới đây là một phương án đo độc lập.

| Phương án | Thứ tự chạy |
| --- | --- |
| Baseline | `baseline.sql` |
| Viết lại | `rewrite.sql` |
| Chỉ mục | `index_setup.sql` → `baseline.sql` → `index_teardown.sql` |
| Thống kê | `stats_setup.sql` → `baseline.sql` → `stats_teardown.sql` |
| Kết hợp | `combined_setup.sql` → `rewrite.sql` → `combined_teardown.sql` |

Ghi kết quả ở bước truy vấn trước khi chạy teardown. Với chỉ mục, có thể đo thêm `rewrite.sql` sau `baseline.sql` để đánh giá chỉ mục kết hợp viết lại.
