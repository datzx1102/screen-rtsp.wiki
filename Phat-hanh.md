# Phát hành trên GitHub

Mở [Test and release](https://github.com/datzx1102/screen-rtsp/actions/workflows/ci-release.yml), bấm **Run workflow**, chọn nhánh **main** và nhập phiên bản mới dạng `X.Y.Z`. Để trống ô phiên bản nếu chỉ muốn chạy CI.

Runner Ubuntu 22.04 build và kiểm thử bằng phiên bản đã nhập. Khi CLI, RTSP và GUI đều đạt, workflow cập nhật phiên bản Cargo trên `main`, tạo tag `vX.Y.Z` tại cùng commit rồi đăng AppImage và SHA-256 lên [Releases](https://github.com/datzx1102/screen-rtsp/releases). Nếu `main` có commit mới trong lúc CI chạy, hãy chạy lại từ đầu trên `main` mới. Nếu bước tải tệp lên Releases bị gián đoạn sau khi tạo tag, dùng **Re-run failed jobs** của lượt đó.

Pull request và push lên `main` vẫn tự chạy CI. Bạn cũng có thể cập nhật phiên bản Cargo rồi push tag khớp phiên bản để phát hành.

## Kiểm tra sau khi đăng

Mở bản phát hành, tải cả AppImage và tệp checksum vào một thư mục trống. Từ thư mục đó, xác minh nội dung và phiên bản được nhúng.

```sh
sha256sum -c -- screen-rtsp-*.AppImage.sha256 &&
  chmod +x ./screen-rtsp-*.AppImage &&
  ./screen-rtsp-*.AppImage --appimage-extract-and-run --version
```

Tên tệp, tag và phiên bản chương trình phải khớp nhau. Ghi kết quả đã nghiệm thu vào [nhật ký](https://github.com/datzx1102/screen-rtsp/wiki/Nhat-ky-nghiem-thu). README dùng liên kết [bản phát hành mới nhất](https://github.com/datzx1102/screen-rtsp/releases/latest) cho mọi phiên bản.
