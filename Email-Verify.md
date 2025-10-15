### ✉️ Email Verification (Xác thực Email)

---

### 🧭 Tổng quan

Nhiều ứng dụng web yêu cầu người dùng xác minh địa chỉ email trước khi sử dụng. Thay vì buộc bạn phải tự tay triển khai lại tính năng này cho mỗi ứng dụng, Laravel cung cấp các dịch vụ tích hợp tiện lợi để gửi và xác minh yêu cầu xác minh email.

Laravel cung cấp sẵn cơ chế hỗ trợ xác thực email thông qua **`MustVerifyEmail` interface**.

---

### Cấu hình Model User

Trong model **`app/Models/User.php`**, implement interface:

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable implements MustVerifyEmail
{
    use Notifiable;

    // ...
}
```

Sau khi triển khai `interface` người dùng mới đăng ký sẽ tự động nhận được email chứa liên kết xác minh email. Việc này diễn ra liền mạch vì Laravel tự động đăng ký trình `Illuminate\Auth\Listeners\SendEmailVerificationNotification` **[event](https://laravel.com/docs/12.x/events)** cho `Illuminate\Auth\Events\Registered` sự kiện.

Kích hoạt sự kiện

```php
use Illuminate\Auth\Events\Registered;

event(new Registered($user));
```

### Routing

```php
Route::get('/email/verify', function () {
    return view('auth.verify-email');
})->middleware('auth')->name('verification.notice');
```

### Xác minh email

```php
use Illuminate\Foundation\Auth\EmailVerificationRequest;

Route::get('/email/verify/{id}/{hash}', function (EmailVerificationRequest $request) {
    $request->fulfill();

    return redirect('/home');
})->middleware(['auth', 'signed'])->name('verification.verify');
```

### Gửi lại yêu cầu xác minh email

```php
use Illuminate\Http\Request;

Route::post('/email/verification-notification', function (Request $request) {
    $request->user()->sendEmailVerificationNotification();

    return back()->with('message', 'Verification link sent!');
})->middleware(['auth', 'throttle:6,1'])->name('verification.send');
```

### Tùy chỉnh template email

```php
use Illuminate\Auth\Notifications\VerifyEmail;
use Illuminate\Notifications\Messages\MailMessage;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // ...

    VerifyEmail::toMailUsing(function (object $notifiable, string $url) {
        return (new MailMessage)
            ->subject('Verify Email Address')
            ->line('Click the button below to verify your email address.')
            ->action('Verify Email Address', $url);
    });
}
```
