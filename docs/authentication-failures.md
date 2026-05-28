# A07:2025 - Authentication Failures

## ¿Qué es?

**Authentication Failures** ocurre cuando la aplicación no verifica correctamente la identidad del usuario o no protege sus sesiones. En Laravel 13 incluye contraseñas débiles, falta de MFA en cuentas sensibles, sesiones largas sin rotación, APIs con tokens demasiado amplios, recuperación de contraseña insegura y ausencia de rate limiting.

## Impacto

- Toma de cuentas por fuerza bruta, credential stuffing o phishing.
- Reutilización de sesiones robadas.
- Acceso persistente con tokens filtrados.
- Compromiso de cuentas administrativas.

## Cómo ocurre en Laravel 13

```php
# Vulnerable: login sin rate limiting ni validación robusta.
if (Auth::attempt($request->only('email', 'password'))) {
    return redirect('/dashboard');
}
```

## Mitigación en Laravel 13

Usar starter kits oficiales o paquetes Laravel mantenidos para autenticación, y reforzar los flujos sensibles.

```php
$credentials = $request->validate([
    'email' => ['required', 'email'],
    'password' => ['required', 'string'],
]);

if (Auth::attempt($credentials)) {
    $request->session()->regenerate();

    return redirect()->intended('dashboard');
}

throw ValidationException::withMessages([
    'email' => 'Las credenciales no son válidas.',
]);
```

Configurar límites por usuario/IP:

```php
RateLimiter::for('login', function (Request $request) {
    return Limit::perMinute(5)->by(Str::lower($request->input('email')).'|'.$request->ip());
});
```

Para APIs, usar Sanctum o Passport según el caso y emitir tokens con habilidades/scope mínimo.

## Checklist

- Regenerar sesión después de login.
- Aplicar rate limiting a login, registro, recuperación y MFA.
- Exigir MFA para administradores y acciones críticas.
- Usar hashes de contraseña fuertes con `Hash`.
- Revocar tokens al cerrar sesión, cambiar contraseña o detectar riesgo.
- No revelar si un correo existe durante login o recuperación.

## Referencias

- [OWASP A07:2025 - Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/)
- [Laravel 13 Authentication](https://laravel.com/docs/13.x/authentication)
- [Laravel 13 Fortify](https://laravel.com/docs/13.x/fortify)
- [Laravel 13 Sanctum](https://laravel.com/docs/13.x/sanctum)
