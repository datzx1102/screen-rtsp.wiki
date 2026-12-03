# Tham chiếu dòng lệnh

Dùng cùng một tệp AppImage để mở GUI hoặc chạy máy chủ RTSP. Các ví dụ giả sử thư mục hiện tại chứa đúng một tệp `screen-rtsp-*.AppImage` đã có quyền thực thi. Nếu chạy binary biên dịch từ mã nguồn, thay `./screen-rtsp-*.AppImage` bằng đường dẫn tới `screen-rtsp`.

## Lệnh và trợ giúp

| Cú pháp sau tên chương trình | Tác dụng |
| --- | --- |
| Không truyền đối số hoặc `gui` | Mở tab **Settings**. Chọn màn hình rồi bấm **Start streaming** để phát. |
| `list` | Trên X11, in từng màn hình đang hoạt động theo dạng tên và hình học `WIDTHxHEIGHT+X+Y`. Trên Wayland, in hướng dẫn mở hộp thoại chọn màn hình. |
| `serve [OPTIONS]` | Chọn màn hình và mở máy chủ tại đường dẫn cố định `/screen`. Khi sẵn sàng, chương trình in một dòng bắt đầu bằng `RTSP ready` kèm URL. Nhấn **Ctrl+C** để dừng và giải phóng cổng. |
| `-h`, `--help`, `help` | Xem danh sách lệnh. Dùng `serve --help` hoặc `help serve` để tra tùy chọn phát. `gui` và `list` cũng nhận `-h` hoặc `--help`. |
| `-V`, `--version` | In phiên bản của chính chương trình đang chạy. Đặt cờ này ngay sau tên chương trình. |

## Tất cả tùy chọn của serve

Đặt các cờ sau từ khóa `serve`. Ví dụ, `serve --port 9000 --stats` đổi cổng và bật thống kê. Bỏ qua một cờ để dùng giá trị mặc định của cờ đó.

| Đối số | Mặc định | Giá trị và cách sử dụng |
| --- | --- | --- |
| `--monitor NAME` | X11 tự chọn nếu chỉ có một màn hình. Wayland mở hộp thoại. | Trên X11, chép đúng tên từ `list`, ví dụ `--monitor DP-6`. Đặt tên chứa khoảng trắng trong dấu ngoặc kép. Khi có nhiều màn hình, CLI yêu cầu chỉ rõ tên. Trên Wayland, bỏ cờ này rồi chọn một màn hình trong hộp thoại chia sẻ. |
| `--bind IP` | `127.0.0.1` | Địa chỉ IPv4 hoặc IPv6 của máy phát. Dùng IP LAN để máy khác xem, `::1` để xem qua IPv6 trên cùng máy, hoặc `0.0.0.0` / `::` để lắng nghe trên mọi giao diện thuộc họ địa chỉ tương ứng. Khi lắng nghe trên mọi giao diện, máy xem kết nối bằng IP thực của máy phát. |
| `--port PORT` | `8554` | Số nguyên từ 1 đến 65535. Chọn một cổng còn trống và dùng cùng số cổng trong URL ở máy xem. |
| `--fps FPS` | `30` | Tốc độ khung hình mục tiêu, từ 1 đến 120 khung/giây. Dùng `--stats` để xem tốc độ đạt được khi có người xem. |
| `--bitrate KBIT/S` | `4000` | Bitrate video mục tiêu, từ 1 đến 2048000 kbit/s. Riêng `--codec h265 --encoder cpu` có giới hạn 102400 kbit/s. Ví dụ, `--bitrate 6000` đặt mục tiêu 6 Mbit/s. |
| `--resolution SIZE` | `original` | `original` dùng kích thước nguồn, `1080p` xuất 1920×1080, `720p` xuất 1280×720. Để nhập kích thước riêng, dùng `WIDTHxHEIGHT`, ví dụ `1080x1920`. Chấp nhận dấu `x`, `X` hoặc `×`. Mỗi chiều phải là số chẵn từ 2 đến 32766 pixel, trong khả năng của encoder. Khi tỷ lệ nguồn khác khung đích, ứng dụng giữ tỷ lệ hình và thêm viền. |
| `--codec CODEC` | `h264` | `h264` (H.264/AVC) hoặc `h265` (H.265/HEVC). Chọn codec mà máy xem có thể giải mã. |
| `--encoder ENCODER` | `cpu` | `cpu` dùng x264 hoặc x265. `nvidia` dùng NVENC và cần GPU cùng driver hỗ trợ codec đã chọn. Nếu khởi tạo NVENC thất bại, máy chủ báo lỗi. Chạy lại với `--encoder cpu` để dùng CPU. |
| `--low-cpu` | Tự động với H.264 đến 1080p30 khi biết kích thước đầu ra | Cờ tùy chọn để ép giới hạn số luồng CPU kể cả với H.265 hoặc đầu ra lớn hơn. Có thể làm giảm FPS. Chỉ dùng cùng encoder CPU. [Cách chọn tự động](https://github.com/datzx1102/screen-rtsp/wiki/Cau-hinh-luong) |
| `--stats`, `--stat` | Tắt | Hai tên cho cùng một cờ, không nhận giá trị. In thống kê luồng, tài nguyên máy phát và từng client mỗi giây. Trong GUI, mở tab **Monitoring** để xem các số liệu này. |
| `-h`, `--help` | — | In trợ giúp cho `serve` rồi thoát. |

## Ví dụ từ chọn màn hình đến xem luồng

**X11, màn hình dọc và cổng riêng.** Trên máy phát, dùng `list` để lấy tên rồi chạy `serve`. Ví dụ sau xuất video dọc 1080×1920 qua H.264 trên CPU.

```sh
./screen-rtsp-*.AppImage list
./screen-rtsp-*.AppImage serve --monitor DP-6 --resolution 1080x1920 \
  --bind 127.0.0.1 --port 9000 --fps 30 --bitrate 6000 --stats
```

Trong terminal khác trên cùng máy, mở URL bằng FFplay. Với VLC, dán cùng URL vào **Media → Open Network Stream**.

```sh
ffplay -rtsp_transport tcp rtsp://127.0.0.1:9000/screen
```

**Wayland, phát qua LAN.** Thay `192.168.1.20` bằng IP của máy phát. Sau khi chạy lệnh, chọn màn hình trong hộp thoại của desktop. Máy xem truy cập `rtsp://192.168.1.20:8554/screen`. Luồng cho phép người kết nối tới cổng xem trực tiếp, nên chỉ chia sẻ qua mạng tin cậy.

```sh
./screen-rtsp-*.AppImage serve --bind 192.168.1.20 --resolution 720p --stats
```

**IPv6 trên cùng máy.** Dùng `--bind ::1` trên máy phát và URL `rtsp://[::1]:8554/screen` trên máy xem. Đặt URL trong dấu nháy khi truyền cho shell.

## Khi lệnh trả về lỗi

- Nếu thấy `Multiple monitors are active`, chạy `list` rồi thêm `--monitor` với đúng tên màn hình X11.
- Nếu thấy `DISPLAY is not set`, chạy lệnh trong terminal của phiên desktop X11 đang đăng nhập.
- Nếu thấy `Could not listen for RTSP`, kiểm tra IP thuộc máy phát và cổng còn trống. Nếu đổi cổng, cập nhật cả URL phía máy xem.
- Nếu thấy `Awaiting RTCP` trong thống kê, client chưa gửi báo cáo chất lượng phù hợp. Xem ý nghĩa các trường tại [Giám sát](https://github.com/datzx1102/screen-rtsp/wiki/Giam-sat).

Để ghi luồng ra tệp, cấu hình driver NVIDIA hoặc chạy AppImage trên máy thiếu FUSE, xem [Cấu hình luồng](https://github.com/datzx1102/screen-rtsp/wiki/Cau-hinh-luong).
