# Đóng góp cho anreal009-config

Tạo nhánh riêng từ nhánh mặc định đã cập nhật. Ghi lại mã commit bằng `git rev-parse HEAD` và phiên bản công cụ để người khác chạy lại. Tách thay đổi theo từng lỗi và kèm ca thử tái hiện.

Dùng Python 3.12. Thử cấu hình trên bản sao. Giữ bản cấu hình trước để có thể khôi phục. Không gửi khóa TLS, hồ sơ VPN, cookie hoặc nội dung yêu cầu.

## Kiểm tra từ thư mục gốc

```sh
python .github/scripts/validate.py
python .github/scripts/test_sync_rules.py
python .github/scripts/audit_routes.py