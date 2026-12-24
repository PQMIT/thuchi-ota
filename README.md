# Trang cài đặt

Repo này chỉ chứa các gói **đã mã hóa** (AES-256): `ios.bin`, `android.bin`.
Workflow `Deploy` giải mã bằng secret `OTA_KEY` và đăng lên GitHub Pages thành
**một trang chung cho iOS và Android**, ở một đường dẫn bí mật cố định (suy ra
từ khóa, chỉ gửi qua Telegram). Không có khóa ký, mật khẩu hay token nào ở đây.
