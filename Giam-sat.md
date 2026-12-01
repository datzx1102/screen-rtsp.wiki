# Giám sát luồng và client

Khi đang phát, mở tab **Monitoring**. Số liệu được cập nhật mỗi giây. Trên CLI, thêm `--stats` hoặc `--stat` khi mở server.

```sh
./screen-rtsp-*.AppImage serve --monitor DP-6 --stats
```

`RTSP stats` hiển thị số client đang xem, FPS, bitrate và khung bị bỏ. `RTSP monitor` hiển thị số liệu hệ thống và encoder. `RTSP clients` hiển thị từng kết nối TCP/UDP cùng phản hồi RTCP.

| Chỉ số | Cách đọc |
| --- | --- |
| Viewers, FPS, kbit/s, Dropped frames | Số kết nối đang PLAY, khung/giây và kbit/s thực tại đầu ra encoder dùng chung, tổng khung bị loại ở hàng đợi trước encoder từ đầu phiên. |
| Output size và Uptime | Kích thước video encoder đã thương lượng và số giây từ khi server bắt đầu. |
| Total send rate | Tốc độ gửi tổng cộng qua các socket TCP của server và các đích UDP, gồm dữ liệu RTP/RTCP và điều khiển RTSP. |
| Capture queue và Encoding latency | Số khung đang chờ trên sức chứa, và thời gian trung bình từ đầu vào đến đầu ra encoder của các khung khớp timestamp trong kỳ đo. |
| Process CPU và NVENC | CPU của tiến trình phát, 100% tương ứng toàn bộ CPU logic đang online của máy. Dùng trọn một lõi trên máy 8 CPU logic tương ứng 12,5%. NVENC là mức sử dụng bộ mã hóa trên từng GPU của máy, lấy từ `nvidia-smi` khoảng hai giây một lần. Dấu — nghĩa là chưa có số đo. |
| RTSP clients | IP, giao thức TCP/UDP, trạng thái, thời gian kết nối và cổng tương ứng. Mất gói (%) và jitter (ms) lấy từ báo cáo RTCP gần nhất của chính client. Khi client chưa gửi báo cáo phù hợp, giao diện hiển thị **Awaiting RTCP**. |

![Tab Monitoring khi có hai client qua TCP và UDP](https://raw.githubusercontent.com/wiki/datzx1102/screen-rtsp/images/giao-dien.png)
