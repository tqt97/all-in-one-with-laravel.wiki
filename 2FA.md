```
composer require pragmarx/google2fa-laravel
composer require bacon/bacon-qr-code

```

```
php artisan make:migration add_google2fa_to_users_table --table=users
```

```
public function up()
{
    Schema::table('users', function (Blueprint $table) {
        $table->string('google2fa_secret')->nullable();
    });
}
```

```
use PragmaRX\Google2FAQRCode\Google2FA;
use Illuminate\Support\Facades\Auth;

public function enable()
{
    $user = Auth::user();
    $google2fa = app('pragmarx.google2fa');

    $secret = $google2fa->generateSecretKey();
    $user->google2fa_secret = $secret;
    $user->save();

    $qrCodeUrl = $google2fa->getQRCodeInline(
        config('app.name'),
        $user->email,
        $secret
    );

    return view('auth.2fa_setup', compact('qrCodeUrl', 'secret'));
}

```

```
if ($user->google2fa_secret) {
    Auth::logout();
    session(['2fa:user:id' => $user->id]);
    return redirect()->route('2fa.verify');
}

```

```
Route::get('/2fa/verify', [TwoFactorController::class, 'showVerifyForm'])->name('2fa.verify');
Route::post('/2fa/verify', [TwoFactorController::class, 'verifyCode']);
```

```public function verifyCode(Request $request)
{
    $google2fa = app('pragmarx.google2fa');
    $user = User::find(session('2fa:user:id'));

    if ($google2fa->verifyKey($user->google2fa_secret, $request->input('otp'))) {
        Auth::login($user);
        session()->forget('2fa:user:id');
        return redirect('/home');
    }

    return back()->withErrors(['otp' => 'Mã không đúng, vui lòng thử lại.']);
}

```