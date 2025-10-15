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

### Sử dụng queue để chạy nền

Tạo 2 file

```php
php artisan make:notification Auth/VerifyEmailQueued
php artisan make:notification Auth/ResetPasswordQueued
```

#### Áp dụng cho Email

```php
# App\Notifications\Auth\VerifyEmailQueued.php

<?php

namespace App\Notifications\Auth;

use Illuminate\Auth\Notifications\VerifyEmail;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;

class VerifyEmailQueued extends VerifyEmail implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new notification instance.
     */
    public function __construct()
    {
        // specifying queue is optional but recommended
        $this->queue = 'auth';
    }
}

```

#### Áp dụng cho reset password

```php
# App\Notifications\Auth\ResetPasswordQueued.php

<?php

namespace App\Notifications\Auth;

use Illuminate\Auth\Notifications\ResetPassword;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;

class ResetPasswordQueued extends ResetPassword implements ShouldQueue
{
    use Queueable;

    public $token;

    public function __construct($token)
    {
        // required to persist the token for the queue
        $this->token = $token;
        // specifying queue is optional but recommended
        $this->queue = 'auth';
    }
}

```
Sau đó override lại method trong model `User`

```php
# App/Models/User.php

<?php

class User extends Authenticatable implements MustVerifyEmail
{
 ...
    /**
     * Send the email verification notification.
     *
     * @return void
     */
    public function sendEmailVerificationNotification()
    {
        $this->notify(new \App\Notifications\Auth\VerifyEmailQueued);
    }

    /**
     * Send the password reset notification.
     *
     * @param  string  $token
     * @return void
     */
    public function sendPasswordResetNotification($token)
    {
        $this->notify(new \App\Notifications\Auth\ResetPasswordQueued($token));
    }
```

Bây giờ, Chạy queue và kiểm tra
```
php artisan queue:work
```

>Chú ý: Nếu bạn đã chỉ định tên hàng đợi trong hàm tạo của mình

```
php artisan queue:work --queue=auth
```
Bạn nên Chỉnh sửa cấu hình mật khẩu và thay đổi thông báo giới hạn thành thông báo tốt hơn.

```resources/lang/en/passwords.php```

Ví dụ : ```'throttled' => 'You\'ve requested a password reset recently, please wait before retrying.',```


