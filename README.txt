EMR - Android WebView app

Ứng dụng mở trực tiếp:
https://chauhuynh0104.github.io/benhan/bschau.html

Đã cấu hình:
- Tên ứng dụng: EMR
- Icon: ảnh Âm Dương do bạn cung cấp
- Giữ status bar Android hiển thị (giờ, sóng, pin)
- Hỗ trợ pinch-to-zoom bằng hai ngón tay
- JavaScript và DOM Storage bật để website hoạt động
- Nút Back quay lại trang trước trong WebView

CÁCH BUILD APK:
1. Cài Android Studio (bản ổn định mới) và Android SDK Platform 35.
2. Giải nén thư mục EMR_Android_Project.
3. Android Studio > Open > chọn thư mục EMR_Android_Project.
4. Chờ Gradle Sync hoàn tất.
5. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug nằm tại: app/build/outputs/apk/debug/app-debug.apk

Lưu ý:
- Đây là project Android Studio đầy đủ mã nguồn; môi trường tạo file hiện tại không có Android SDK/Gradle nên chưa thể biên dịch APK trực tiếp tại đây.
- Điện thoại cần có Internet để tải website.
- Pinch-to-zoom được bật ở lớp WebView. Nếu trang HTML có cấu hình viewport khóa zoom bằng maximum-scale/user-scalable=no, cần bỏ giới hạn đó trong HTML để cử chỉ zoom hoạt động trên mọi nội dung.
