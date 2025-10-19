Sử dụng 3 packages dưới đây
```
composer require pragmarx/google2fa-laravel
composer require bacon/bacon-qr-code
composer require pragmarx/recovery
```
Tthêm 3 cột này vào **migration** cho bảng `users`
```php
$table->text('two_factor_secret')->after('password')->nullable();
$table->text('two_factor_recovery_codes')->after('two_factor_secret')->nullable();
$table->timestamp('two_factor_confirmed_at')->after('two_factor_recovery_codes')->nullable();
```

Logic như sau:
- Tạo ra 1 middleware để check xem người dùng đã có `two_factor_secret` chưa hoặc session `google2fa.session_var` có `true` không để biết người dùng có bật 2FA hay không hoặc là đã xác thực 2FA rồi
- Ở phần thiết lập hiển thị form để bật 2FA thì render sẵn QR image, 1 serect key sẵn và lưu chúng trong session và recovery codes để người dùng lưu lại sử dụng phòng trường hợp mất thiết bị xác thực
- Ở phương thức kích hoạt: Người dùng quét QR để thiết lập ứng dụng xác thực -> lấy mã OTP và điền vào form xác thực. Tiếp theo tiến hành lưu recovery codes, serect vào DB thông qua giá trị lấy từ session và thiết lập session `google2fa.session_var` có giá trị `true` đồng thời logout để bắt người dùng đăng nhập lại
- Ở phương thức hủy kích hoạt 2FA thì tiến hành thiết lập session `google2fa.session_var` có giá trị `false`
- Ở phương thức verify OTP: người dùng nhập OTP lấy từ ứng dụng -> kiểm tra `OTP` hoặc `recovery code` để xác thực chúng
`

> Thông tin chi tiết trong PR: (https://github.com/tqt97/all-in-one-with-laravel/pull/2)