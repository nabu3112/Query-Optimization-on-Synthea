# Q3 – Báo cáo tổng hợp lượt khám theo tháng

Q3 tổng hợp lượt khám, bệnh nhân, quan sát và chi phí theo năm, tháng và loại hình khám.

## Cấu trúc

`postgres/` và `mysql/` chứa truy vấn baseline, truy vấn viết lại và các tập lệnh chỉ mục, thống kê, tổ hợp. PostgreSQL có thêm `matview_*.sql` cho materialized view. MySQL dùng `summary_*.sql` cho bảng tổng hợp.

## Thứ tự chạy thực nghiệm

Thực hiện riêng trong `postgres/` và `mysql/`. Mỗi dòng dưới đây là một phương án đo độc lập.

| Phương án | Thứ tự chạy |
| --- | --- |
| Baseline | `baseline.sql` |
| Viết lại | `rewrite.sql` |
| Chỉ mục | `index_setup.sql` → `baseline.sql` → `index_teardown.sql` |
| Thống kê | `stats_setup.sql` → `baseline.sql` → `stats_teardown.sql` |
| Materialized view (PostgreSQL) | `matview_setup.sql` → `matview_query.sql` → `matview_teardown.sql` |
| Bảng tổng hợp (MySQL) | `summary_setup.sql` → `summary_query.sql` → `summary_teardown.sql` |
| Kết hợp | `combined_setup.sql` → `matview_query.sql` (PostgreSQL) hoặc `summary_query.sql` (MySQL) → `combined_teardown.sql` |

Chạy từng dòng phù hợp với hệ quản trị. Ghi thời gian đọc, thời gian tạo hoặc làm mới và dung lượng của đối tượng tổng hợp. Các tệp truy vấn báo cáo lưu sẵn chứa hai phép đo đọc.
