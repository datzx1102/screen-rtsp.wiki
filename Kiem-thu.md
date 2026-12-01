# Kiểm thử và nghiệm thu

Chạy các lệnh tại thư mục gốc của repo sau khi cài [các gói build](https://github.com/datzx1102/screen-rtsp/wiki/Bien-dich-va-dong-goi).

```sh
sudo apt install shellcheck python3-flake8 desktop-file-utils
./scripts/lint.sh
python3 -m unittest discover -s scripts
cargo test --locked
cargo build --locked
sudo apt install xvfb xauth x11-xserver-utils ffmpeg dbus-daemon python3-dbus python3-gi
python3 scripts/acceptance.py
/usr/bin/python3 scripts/portal-acceptance.py target/debug/screen-rtsp
```

Để kiểm tra giao diện của chính bản phát hành trên X11 ảo, chạy

```sh
sudo apt install at-spi2-core python3-gi gir1.2-atspi-2.0 gir1.2-gtk-3.0
version=$(cargo metadata --no-deps --locked --format-version 1 | python3 -c 'import json,sys; print(next(p["version"] for p in json.load(sys.stdin)["packages"] if p["name"] == "screen-rtsp"))')
/usr/bin/python3 scripts/gui-acceptance.py "dist/screen-rtsp-${version}-x86_64.AppImage"
```

Để kiểm tra thêm cả H.264/NVENC và H.265/NVENC, thêm `--nvidia` vào lệnh `acceptance.py` hoặc `gui-acceptance.py` trên máy có GPU hỗ trợ. Mặc định hai bài kiểm tra chạy H.264 và H.265 trên CPU.

Bài X11 chạy Xvfb riêng, dựng hai màn hình cạnh nhau rồi kiểm tra pixel, kích thước, codec, đổi nội dung khi đang xem, hai client và kết nối lại. Bài portal chạy D-Bus riêng để kiểm tra yêu cầu chọn đúng một màn hình, hủy hộp thoại và thu hồi quyền. Có thể truyền đường dẫn binary release vào cả hai script.

Khi nghiệm thu trên desktop thật, mở luồng trong client, di chuyển một cửa sổ trên màn hình đã chọn rồi đối chiếu với bản xem trước. Kết quả đã chạy trên máy phát nằm trong [nhật ký nghiệm thu](https://github.com/datzx1102/screen-rtsp/wiki/Nhat-ky-nghiem-thu).

## Ma trận nghiệm thu

| Tính năng | Ca kiểm thử và tiêu chí đạt | Nơi chạy |
| --- | --- | --- |
| Cấu hình CLI | Giá trị mặc định H.264/CPU, loopback, 30 FPS, 4000 kbit/s. Từ chối cổng, IP, codec, encoder, FPS, bitrate và kích thước sai. Kiểm tra biên x265, ảnh dọc, siêu rộng, dấu ×, hai chiều chẵn. | Rust unit và tests/cli.rs, CI |
| Chọn nguồn X11 | Liệt kê hai monitor RandR, báo thiếu hoặc sai tên, xử lý thiếu DISPLAY. Chọn RIGHT có tọa độ lệch và chỉ nhận màu của RIGHT khi màn hình đổi nội dung. | Rust và scripts/acceptance.py, CI |
| Wayland | Yêu cầu chọn một màn hình qua portal, hủy hộp thoại trả lỗi, thu hồi quyền dừng server. Kiểm tra thêm pixel sau đổi màu và kết nối lại trên Sway/PipeWire. | scripts/portal-acceptance.py trên CI, Sway ở máy nghiệm thu |
| Video 1080p | Mỗi codec có client đầu xem qua TCP. Client thứ hai vào bằng UDP rồi kết nối lại qua TCP. Kiểm tra đúng số byte và đúng màu từ khung đầu tới khung 95 ở mỗi lượt. Bắt lỗi giải mã và nguồn kết thúc sớm. | scripts/acceptance.py, CPU trên CI, thêm --nvidia trên máy có GPU |
| RTP và ghi tệp | Đối chiếu RTP-Info của PLAY với gói đầu, thứ tự gói TCP và nhịp timestamp RTP 90 kHz qua nhiều khung. Ghi MKV bằng FFmpeg, kiểm tra 45 timestamp tăng liên tiếp. | scripts/rtp_timing.py và scripts/acceptance.py |
| Giám sát | Khi có hai client, CLI báo đủ hai transport, kích thước, độ trễ, hàng đợi, FPS, bitrate và CPU trong khoảng 0–100%. GUI nhận RTCP từng client và trở về 0 sau ngắt. Kiểm thử hàng đợi quá tải đối chiếu số khung đầu vào, đầu ra và khung bị bỏ. | Rust, CLI và GUI, CI |
| GUI và vòng đời | Chuyển tab, cấu hình codec/encoder, Gốc/720p/1080p/tùy chỉnh, sửa kích thước lẻ, sao chép URL. Phục hồi khi cổng bận, dừng, phát lại và đóng khi đang xem phải giải phóng cổng. | scripts/gui-acceptance.py trên AppImage, CI và máy có GPU |
| Triển khai | Build AppImage, kiểm tra phiên bản, SHA-256, chạy CLI và GUI trên chính gói. Kiểm tra nhập version đúng/sai, giữ version dependency và xử lý Cargo.lock thiếu gói gốc. | Unit Python và workflow Test and release |
| Tương thích máy đích | Chạy AppImage trong Ubuntu 24.04 x86_64 tách khỏi thư viện build. Trên máy NVIDIA đối chiếu codec và PID trong nvidia-smi. Khi ẩn GPU, yêu cầu NVENC phải trả lỗi trước khi báo URL. | Máy nghiệm thu |
| Desktop vật lý | Chọn đúng màn hình, chuyển động trên màn hình phải xuất hiện ở client. Trên GNOME Wayland, người dùng cấp quyền qua hộp thoại của desktop. | Nghiệm thu trực tiếp |
