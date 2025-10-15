# ✉️ Email Verification (Xác thực Email)

---

## 🧭 Tổng quan

Tính năng này giúp người dùng **xác minh địa chỉ email sau khi đăng ký tài khoản**.  
Laravel cung cấp sẵn cơ chế hỗ trợ xác thực email thông qua **`MustVerifyEmail` interface**.

---

## ⚙️ 1. Cấu hình Model User

Trong model `app/Models/User.php`, implement interface:

```php
use Illuminate\Contracts\Auth\MustVerifyEmail;

class User extends Authenticatable implements MustVerifyEmail
{
    use HasFactory, Notifiable;
}
