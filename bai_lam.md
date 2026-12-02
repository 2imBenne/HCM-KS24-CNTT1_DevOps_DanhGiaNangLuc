# Bài làm DevOps – ShopLite

Họ tên: Lâm Gia Huy
Mã sinh viên: PTIT-HCM-015
Lớp: HCM-K24-CNTT1
Repository:https://github.com/2imBenne/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git - [X] 4.1.2 Nginx - [X] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile - [X] 4.2.2 docker-compose - [X] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| #   | Hiện tượng (lỗi gì, xem ở đâu)                                                                                                                                  | Nguyên nhân                                                                                          | Cách sửa                                                                       | Kiểm chứng bằng lệnh nào                                                                                                                                           |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Trong junior/docker-compose.yml, PostgreSQL tạo database shop nhưng app tìm shoplite, nên hai cấu hình không khớp. Shop cũng có thể chạy trước khi DB sẵn sàng. | Tên database không khớp, depends_on chỉ chờ container khởi động chứ chưa chờ DB sẵn sàng.            | Đổi tên DB cho khớp, thêm healthcheck cho DB và shop, cho shop đợi DB healthy. | docker compose --env-file junior/.env.example -f junior/docker-compose.yml config chạy qua. Chưa chạy được compose up vì Docker Engine không kết nối được.         |
| 2   | Trong junior/docker-compose.yml và junior/nginx/default.conf, web gọi nhầm service api, mount sai đường dẫn cấu hình và proxy tới cổng 8080.                    | Tên service sai, mount thư mục vào đường dẫn của file, cổng proxy không khớp với cổng 9090 của shop. | Đổi service thành shop, mount đúng file default.conf và proxy tới shop:9090.   | docker compose --env-file junior/.env.example -f junior/docker-compose.yml config và git diff --check chạy qua. Chưa thử curl vì Docker Engine không kết nối được. |

### Pipeline phát hành (release.yml): lỗi đã sửa

### Nhật ký dùng AI

| #   | Bạn hỏi AI điều gì                                                                                                          | AI gợi ý gì                                                                                                                        | Bạn giữ / sửa / bỏ, vì sao                                                                                                                                                                 |
| --- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Vì sao shop không kết nối đúng database khi chạy Compose                                                                    | So sánh POSTGRES_DB với DB_NAME, đặt cùng tên rồi thêm healthcheck để shop chờ DB sẵn sàng.                                        | đổi tên DB thành shoplite và cho shop đợi DB healthy vì cấu hình ứng dụng đang tìm DB này.                                                                                                 |
| 2   | Nginx đang cấu hình sai chỗ nào mà không gọi được shop                                                                      | Đổi service api thành shop, mount đúng file default.conf và proxy tới cổng 9090.                                                   | giữ các gợi ý này vì service thực tế tên shop và SERVER_PORT được đề yêu cầu là 9090.                                                                                                      |
| 3   | Healthcheck cho DB và shop nên kiểm tra thế nào                                                                             | Dùng pg_isready cho PostgreSQL và gọi actuator/health của shop bằng wget.                                                          | dùng hai cách này vì đề yêu cầu cả DB và shop chuyển sang healthy. Chưa xác nhận được trạng thái lúc chạy do Docker Engine không kết nối được.                                             |
| 4   | Vì sao workflow phát hành chưa chạy khi push tag và chưa đẩy image lên GHCR                                                 | Chạy workflow theo tag phat-hanh-\*, cấp quyền packages: write, bật push và viết thường tên owner trong đường dẫn image.           | giữ các thay đổi này vì chúng khớp với cách đề yêu cầu đặt tag và tên image. chưa push tag nên chưa xem được kết quả trên Actions.                                                         |
| 5   | Dockerfile hiện tại có build được image chạy ứng dụng Java không. Có nên thêm tag latest và chỉ push sau khi test qua không | Sửa Dockerfile thành hai giai đoạn JDK 17 và JRE 17, chạy bằng user thường; đồng thời gợi ý thêm latest và chặn push nếu test lỗi. | sửa Dockerfile và giữ user thường theo yêu cầu. Chưa thêm latest hay bước chặn theo test vì đó là phần nâng cao riêng; hiện mới xác nhận được jar build thành công, chưa chạy Docker được. |
