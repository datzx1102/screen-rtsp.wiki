# Kiến trúc Screen RTSP

Ứng dụng dùng Rust, GTK4 và GStreamer. Python phục vụ kiểm thử, chuẩn bị phiên bản và tập hợp thư viện khi đóng gói. Người dùng Ubuntu có thể chạy GUI, CLI và server RTSP từ AppImage mà không cần cài Python cho ứng dụng.

## GUI và CLI

`src/main.rs` mở GUI GTK4 khi chạy không có đối số hoặc với `gui`. Lệnh `serve` chọn nguồn trước khi khởi tạo GStreamer để gọi `XInitThreads` trước khi dùng Xlib đa luồng.

`src/gui/` và `src/gui.rs` dùng cùng danh sách monitor và các giá trị cấu hình mặc định với CLI. GUI chạy chính executable của mình với subcommand `serve`, đọc thông báo sẵn sàng và lỗi qua pipe. Dừng phát, đóng cửa sổ hoặc thoát bất thường đều cần giải phóng tiến trình con.

## Capture và RTSP

`src/capture/` quản lý nguồn hình. X11 đọc monitor RandR, tính tọa độ pixel cuối cùng và cố định kích thước nguồn. Với X11 cục bộ (`:0`, `:1.0`, `unix:2`), ximagesrc đọc toàn bộ vùng đã chọn qua MIT-SHM khi máy hỗ trợ. Cách này tránh sao chép khung trước và ghép lại từng vùng thay đổi bằng XDamage. Thuộc tính `remote=true` của ximagesrc cho phép ghi vào bộ đệm có sẵn bằng XGetSubImage khi thiếu MIT-SHM. Kết nối X11 dạng `host:display` vẫn dùng cấu hình mặc định của ximagesrc.

Wayland dùng ashpd để giữ một phiên ScreenCast và mở một PipeWire remote mới khi GStreamer dựng media. Vòng đời của file descriptor gắn với nguồn của media đó để hỗ trợ kết nối lại.

`src/server.rs` tạo một RTP payloader riêng cho mỗi phiên RTSP ở `/screen`. `src/server/producer.rs` dùng chung pipeline capture/encode giữa các client, nối từng appsrc sau khung truy cập ngẫu nhiên và trả lại tài nguyên khi client cuối ngắt. `src/encoding.rs` chọn encoder, định dạng pixel và parser phát access unit có header ở IDR. CPU dùng I420 với x264/x265. Khi biết kích thước đầu ra từ cấu hình hoặc màn hình X11, H.264 tự dùng một luồng x264 nếu cạnh dài ≤ 1920, cạnh ngắn ≤ 1080 và FPS ≤ 30. Với các cấu hình khác, encoder tự chọn số luồng. Cờ CLI `--low-cpu` ép dùng một luồng x264 hoặc giới hạn nhóm luồng xử lý song song của x265 ở tối đa bốn luồng. Trước khi mở server, NVENC trên X11 thử mã hóa một khung theo thứ tự BGRx, BGRA rồi NV12. Plugin NVENC trong AppImage chấp nhận trực tiếp BGRx, định dạng phổ biến của X11 24 bit. Vì luồng video không mã hóa alpha, GPU đọc ba kênh màu ở cùng vị trí như BGRA và bỏ qua byte đệm. Wayland dùng NV12 cho NVENC. GStreamer quản lý các kết nối RTSP. GLib xử lý tín hiệu thoát và theo dõi lúc desktop thu hồi quyền.

[Đặc tả hành vi](https://github.com/datzx1102/screen-rtsp/wiki/Dac-ta) · [Kết quả nghiệm thu](https://github.com/datzx1102/screen-rtsp/wiki/Nhat-ky-nghiem-thu)

## Đóng gói

Định dạng triển khai là AppImage Type 2 cho Ubuntu Desktop x86_64. `scripts/release-appimage.sh` build bằng Cargo và tạo hai tệp trong `dist/`. `packaging/AppRun` thiết lập môi trường để tiến trình phát tìm được GStreamer, các plugin và scanner trong gói. AppRun ưu tiên GTK4 và các thư viện desktop đã cài trong thư mục đa kiến trúc của Ubuntu. Với thư viện còn thiếu, dynamic loader lấy bản dự phòng từ `usr/lib/fallback` trong AppImage. Máy đích cung cấp glibc, phiên hiển thị và driver. Trên Wayland, desktop còn cung cấp dịch vụ PipeWire và portal. Quy trình build và kiểm tra checksum nằm ở trang [Biên dịch và đóng gói](https://github.com/datzx1102/screen-rtsp/wiki/Bien-dich-va-dong-goi).

Trên Ubuntu 22.04, bước đóng gói gọi `scripts/build-nvcodec.sh` để build plugin GStreamer 1.20 có hỗ trợ preset P4 khi driver NVIDIA chỉ cung cấp preset mới. Gói kèm mã nguồn, bản vá và thư viện mã hóa CPU. Máy build có thể tạo AppImage khi không có GPU. Máy phát chỉ cần GPU NVIDIA và driver NVENC khi người vận hành chọn NVIDIA.

## Thu thập số liệu

`src/stats.rs` gắn probe ở đầu ra encoder và đếm khoảng trống trong số thứ tự khung ở đầu ra hàng đợi leaky khi bật `--stats`. Timer lấy trạng thái RTSP của các client. GUI nhận các dòng `RTSP stats` từ tiến trình con. Các preset độ phân giải được áp dụng ở caps sau videoscale.

Tab **Monitoring** nhận thêm các dòng `RTSP monitor` và `RTSP clients`. `src/stats/clients.rs` đọc bộ đếm TCP Linux, các bộ đếm multiudpsink và đối chiếu báo cáo RTCP theo endpoint cùng SSRC. `src/stats/system.rs` quy đổi thời gian CPU của tiến trình sang phần trăm công suất toàn máy theo số CPU logic online và lấy thông tin NVENC ngoài main loop.
