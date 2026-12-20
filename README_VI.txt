SPORTS PLUS - MÃ NGUỒN ANDROID

Mở bằng Android Studio:
1. Giải nén ZIP.
2. Android Studio > Open > chọn thư mục SPORTS_PLUS_Android.
3. Cài Android SDK Platform 35 nếu được hỏi; chờ Gradle Sync.
4. Chạy trên điện thoại Android hoặc Android TV.

API đang kết nối:
https://livesport.io.vn/iptv/api.php

Đã có:
- Giao diện Smart TV nền tối, thương hiệu SPORTS PLUS.
- Tự đồng bộ API khi mở app và nút LÀM MỚI.
- Lưu JSON playlist trong SharedPreferences để dùng offline.
- Danh sách nhóm/kênh, chọn kênh phát bằng Media3 ExoPlayer.
- HLS/M3U8, DASH/MPD, TS, MP4, headers cơ bản.

LƯU Ý:
- Đây là project mã nguồn khởi đầu, chưa phải APK đã biên dịch.
- API hiện tại của bạn trả channels: [] nên ứng dụng sẽ báo chưa có kênh. Hãy thêm kênh enabled=true trên trang quản trị.
- KID/KEY được đọc từ API nhưng inline ClearKey DRM CHƯA được triển khai trong bản này. Cần mẫu MPD ClearKey hợp pháp để hoàn thiện adapter và kiểm thử.
- Logo được nhận trong JSON nhưng chưa hiển thị trong danh sách ở bản đầu.
- PHP URL phải trả redirect hoặc stream tương thích Media3.
- API hiện trả KID/KEY công khai cho ai biết URL; nên bổ sung token/auth trước khi đưa thông tin nhạy cảm lên server.
