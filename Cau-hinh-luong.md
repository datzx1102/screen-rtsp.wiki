# Cấu hình luồng

Các tùy chọn trong tab **Settings** cũng có trên lệnh `serve`. Các ví dụ dưới đây chạy trong thư mục chỉ chứa một AppImage Screen RTSP. Thay `DP-6` bằng tên màn hình mà lệnh `list` hiển thị. Để thay đổi cấu hình trong GUI, bấm **Stop streaming** trước.

| Tùy chọn | Cách dùng |
| --- | --- |
| Màn hình | X11 dùng `--monitor TÊN`. Khi chỉ có một màn hình, ứng dụng tự chọn. Trên Wayland, chạy `serve` và chọn trong hộp thoại ScreenCast. Desktop yêu cầu quyền cho mỗi lần chạy. |
| Độ phân giải | `--resolution original` giữ kích thước gốc. Dùng `1080p`, `720p` hoặc kích thước chẵn như `2560x1080`, `1080x1920`. Mỗi chiều từ 2 đến 32766 pixel, tùy khả năng encoder. Ứng dụng giữ tỷ lệ bằng cách thêm viền khi cần. |
| Codec và encoder | Mặc định `--codec h264 --encoder cpu`. Có thể chọn `h265` và `nvidia` độc lập. Client xem H.265 cần hỗ trợ HEVC qua RTP. |
| FPS và bitrate | Mặc định 30 FPS và 4000 kbit/s. Dùng `--fps` và `--bitrate` để chỉnh. H.265 trên CPU hỗ trợ tối đa 102400 kbit/s. |
| IP và cổng | Mặc định `--bind 127.0.0.1 --port 8554`, đường dẫn `/screen`. Để chia sẻ qua mạng LAN, dùng IP thật của máy phát. |

Trên X11, vùng capture được tính khi bắt đầu. Dừng phát trước khi cắm, rút hoặc sắp xếp lại màn hình, sau đó chọn lại theo bố trí mới.

Trong **Settings**, chọn **Output resolution → Custom** để hiện ô **Width × height (px)**. Ví dụ, nhập `3440x1440` cho màn hình siêu rộng hoặc `1080x1920` cho màn hình dọc. Sau khi bắt đầu phát và có client kết nối, mở **Monitoring** và đối chiếu kích thước ở **Output size**. Tra mọi cờ tương ứng, giá trị mặc định và khoảng hợp lệ trong [Tham chiếu CLI](https://github.com/datzx1102/screen-rtsp/wiki/Tham-chieu-CLI).

## Giảm tải CPU tự động

Với **Video codec → H.264** và **Encoder → CPU**, ứng dụng tự chọn một luồng x264 khi đầu ra có cạnh dài tối đa 1920 pixel, cạnh ngắn tối đa 1080 pixel và tốc độ tối đa 30 FPS. Quy tắc này áp dụng cho màn hình ngang, dọc, độ phân giải tùy chỉnh và các mức 720p, 1080p.

Khi chọn **Original** trên X11, ứng dụng lấy kích thước màn hình đã chọn. Với **Original** trên Wayland, kích thước khung có thể chưa xác định khi tạo encoder. Trong trường hợp đó, khi vượt ngưỡng hoặc khi dùng H.265, ứng dụng để encoder tự chọn số luồng. Ứng dụng chọn cấu hình lúc khởi động luồng.

```sh
./screen-rtsp-*.AppImage serve --monitor DP-6 --stats
```

Một luồng mã hóa có thể làm tăng thời gian xử lý mỗi khung. Khi đã có client, xem **Process CPU**, **Encoding latency**, **FPS** và **Dropped frames** trong tab **Monitoring**. Nếu số khung bị bỏ tăng, có thể chọn NVIDIA NVENC trên máy hỗ trợ, hoặc giảm FPS hay kích thước đầu ra.

## Mã hóa bằng GPU

Máy phát cần GPU NVIDIA hỗ trợ codec đã chọn và driver Linux có thư viện NVENC. Ứng dụng thử mở phiên NVENC trước khi báo URL. Nếu GUI báo lỗi, kiểm tra driver hoặc chọn **CPU**. Chế độ CPU dùng được trên máy thiếu GPU NVIDIA.

```sh
./screen-rtsp-*.AppImage serve --monitor DP-6 --codec h265 --encoder nvidia --resolution 2560x1080
```

## Xem trong mạng LAN

Ví dụ máy phát có IP `192.168.1.20`. Lệnh thứ nhất chạy trên máy phát. Lệnh thứ hai chạy trên máy xem và dùng TCP để truyền điều khiển lẫn video qua cổng 8554.

```sh
./screen-rtsp-*.AppImage serve --monitor DP-6 --bind 192.168.1.20 --port 8554 --fps 25 --bitrate 3500
```

```sh
ffplay -rtsp_transport tcp rtsp://192.168.1.20:8554/screen
```

Server hỗ trợ cả TCP và UDP. Luồng RTSP không mã hóa và không yêu cầu mật khẩu. Chỉ mở cổng trong mạng bạn tin cậy.

## Ghi video bằng FFmpeg

FFmpeg 4.4.2 trên Ubuntu 22.04 có thể suy ra timestamp đầu lớn hơn timestamp kế tiếp khi dò RTSP. Để ghi MKV, dùng giới hạn dò dưới đây rồi sao chép video nén. Lệnh đã được thử với cả H.264 và H.265.

```sh
ffmpeg -rtsp_transport tcp -analyzeduration 1 -probesize 32 \
  -i rtsp://127.0.0.1:8554/screen -c:v copy screen.mkv
```

## Môi trường desktop

Mở ứng dụng bằng tài khoản đang đăng nhập Ubuntu Desktop. Máy đích cung cấp GTK4, PipeWire và driver đồ họa. GNOME Wayland cần `pipewire`, `xdg-desktop-portal` và `xdg-desktop-portal-gnome`. Desktop hiển thị danh sách màn hình và cấp quyền truy cập màn hình đã chọn. [Giao thức ScreenCast](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.ScreenCast.html)

Nếu hệ thống chặn FUSE, chạy AppImage ở chế độ giải nén trong thư mục chứa bản đã tải.

```sh
./screen-rtsp-*.AppImage --appimage-extract-and-run
```
