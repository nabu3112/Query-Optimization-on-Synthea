# Query Optimization on Synthea

Kho mã nguồn phục vụ nghiên cứu thực nghiệm tối ưu truy vấn trên PostgreSQL và đối chiếu với MySQL bằng dữ liệu y tế mô phỏng Synthea.

## Cấu trúc

`workloads/Q1/`, `Q2/`, `Q3/` — Các truy vấn đại diện và tập lệnh tối ưu, chia theo `postgres/` và `mysql/`.

## Cách sử dụng

Nạp dữ liệu Synthea vào hai hệ quản trị, sau đó xem README của từng workload để chạy baseline và các phương án tối ưu. Mỗi phương án có thể dùng các tệp `*_setup.sql` và `*_teardown.sql` để tạo và gỡ đối tượng thử nghiệm. Kiểm tra nội dung tập lệnh reset trước khi chạy vì có thể xóa dữ liệu hoặc đối tượng.

## Dữ liệu

Do giới hạn dung lượng tệp của GitHub, các tệp SQL tạo bảng và nạp dữ liệu được lưu trữ trên Google Drive tại [Dữ liệu](https://drive.google.com/drive/folders/1a3Zs1z79olnyBKH7iIZ1m23sbw2OYSlA?usp=sharing)
