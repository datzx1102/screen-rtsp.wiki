# Biên dịch và đóng gói

Chạy các lệnh tại thư mục gốc của repo. Dùng Rust stable qua rustup, với Cargo và compiler đáp ứng `rust-version` trong [Cargo.toml](https://github.com/datzx1102/screen-rtsp/blob/main/Cargo.toml). Cài các thư viện hệ thống từ kho Ubuntu.

```sh
sudo apt install build-essential pkg-config libunwind-dev libgtk-4-dev libx11-dev libgstrtspserver-1.0-dev \
  gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly \
  gstreamer1.0-x gstreamer1.0-pipewire x11-xserver-utils
cargo build --release --locked
```

Nếu chạy trực tiếp binary Cargo trên Ubuntu 22.04 với driver NVIDIA mới, plugin NVENC của hệ thống có thể báo `Selected preset not supported`. AppImage đã mang theo plugin tương thích. Để dùng bản native trên Ubuntu 22.04, build plugin vào thư mục dự án rồi thêm thư mục đó vào đường dẫn tìm plugin khi chạy.

```sh
sudo apt install meson ninja-build patch curl libffmpeg-nvenc-dev
./scripts/build-nvcodec.sh
GST_PLUGIN_PATH="$PWD/target/nvcodec${GST_PLUGIN_PATH:+:$GST_PLUGIN_PATH}" ./target/release/screen-rtsp
```

## Tạo AppImage trên máy build

Để phát hành cho Ubuntu Desktop 22.04 và 24.04 x86_64, chạy trên **Ubuntu 22.04 x86_64** với các gói build phía trên. Phiên bản trong tên tệp lấy từ `Cargo.toml`. [Hướng dẫn tương thích của AppImage](https://docs.appimage.org/reference/best-practices.html)

```sh
sudo apt install curl python3 squashfs-tools gstreamer1.0-tools meson ninja-build patch libffmpeg-nvenc-dev
./scripts/release-appimage.sh
```

Script build Rust ở chế độ release với `Cargo.lock`. Trên Ubuntu 22.04, script kiểm tra SHA-256 của mã nguồn GStreamer rồi build plugin NVENC hỗ trợ preset P4 của driver mới. Có thể chạy bước này trên máy build không có GPU. Sau khi xác minh runtime AppImage, script đóng gói và chạy `--version` từ chính AppImage trước khi xuất hai tệp vào `dist/`. Có thể tái sử dụng tệp tải về qua `GST_BAD_SOURCE_ARCHIVE` và `APPIMAGE_RUNTIME`. [Hướng dẫn chuyển đổi preset NVENC của NVIDIA](https://docs.nvidia.com/video-technologies/video-codec-sdk/13.0/nvenc-preset-migration-guide/index.html)

AppImage mang theo server GStreamer RTSP, x264/x265, plugin capture, plugin NVIDIA và `xrandr`. Để triển khai, chép AppImage và tệp SHA-256 từ `dist/` sang cùng một thư mục trên máy đích. Để đăng lên GitHub Releases, xem [Phát hành](https://github.com/datzx1102/screen-rtsp/wiki/Phat-hanh).

## Ubuntu Server cài tối thiểu

Bản đóng gói có thư mục `usr/lib/fallback` mang theo GTK4, thư viện X11 và các phụ thuộc cần thiết cho CLI. Để kiểm tra bản triển khai, chạy `./screen-rtsp-*.AppImage --version`. Trên X11, chạy `xrandr --listactivemonitors` rồi `./screen-rtsp-*.AppImage list` trong phiên có quyền truy cập màn hình muốn phát. Khi dùng SSH, phiên chuyển tiếp X11 (`ssh -X`) trỏ về màn hình bên máy kết nối. Máy chỉ có console cần một phiên X11 hoặc Wayland để thu hình. GUI cần thêm cấu hình fontconfig và phông chữ của desktop.

Với AppImage v0.3.8 đã đăng trên Releases, lỗi thiếu `libgtk-4.so.1` khi chạy `list` có thể xử lý bằng `sudo apt install --no-install-recommends libgtk-4-1` trên Ubuntu 22.04 hoặc 24.04. [Gói GTK4 của Ubuntu](https://packages.ubuntu.com/search?keywords=libgtk-4-1)
