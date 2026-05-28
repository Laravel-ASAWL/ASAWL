# A04:2025 - Cryptographic Failures

## ¿Qué es?

**Cryptographic Failures** ocurre cuando datos sensibles se protegen con cifrado inexistente, algoritmos débiles, llaves mal gestionadas o transporte inseguro. En Laravel 13 se relaciona con `APP_KEY`, almacenamiento de secretos, hashing de contraseñas, cookies, TLS, cifrado en reposo y rotación de credenciales.

## Impacto

- Exposición de información personal, financiera o de negocio.
- Robo de sesiones o tokens persistentes.
- Imposibilidad de revocar accesos comprometidos.
- Incumplimiento legal o regulatorio.

## Cómo ocurre en Laravel 13

```php
# Vulnerable: contraseña en texto plano.
User::create([
    'email' => $request->email,
    'password' => $request->password,
]);
```

También es común almacenar tokens de APIs externas sin cifrar o compartir la misma `APP_KEY` entre entornos.

## Mitigación en Laravel 13

Usar hashing para contraseñas y cifrado para secretos recuperables.

```php
use Illuminate\Support\Facades\Hash;

User::create([
    'email' => $validated['email'],
    'password' => Hash::make($validated['password']),
]);
```

```php
use Illuminate\Support\Facades\Crypt;

$encryptedToken = Crypt::encryptString($apiToken);
$apiToken = Crypt::decryptString($encryptedToken);
```

Para modelos Eloquent, preferir casts cifrados cuando el dato deba persistirse cifrado:

```php
protected function casts(): array
{
    return [
        'external_api_token' => 'encrypted',
    ];
}
```

## Checklist

- Generar una `APP_KEY` única por entorno con `php artisan key:generate`.
- Forzar HTTPS y cookies seguras en producción.
- Usar `Hash::make()` y `Hash::check()` para contraseñas.
- Usar `Crypt` o casts `encrypted` para secretos recuperables.
- No registrar tokens, contraseñas, llaves ni payloads sensibles en logs.
- Definir proceso de rotación de llaves y credenciales.

## Referencias

- [OWASP A04:2025 - Cryptographic Failures](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/)
- [Laravel 13 Encryption](https://laravel.com/docs/13.x/encryption)
- [Laravel 13 Hashing](https://laravel.com/docs/13.x/hashing)
