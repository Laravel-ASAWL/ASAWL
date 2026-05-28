# A02:2025 - Security Misconfiguration

## ¿Qué es?

**Security Misconfiguration** agrupa errores de configuración que dejan expuesta una aplicación, sus secretos, su infraestructura o sus controles de seguridad. En Laravel 13 incluye `APP_DEBUG=true` en producción, permisos excesivos, CORS abierto sin necesidad, cabeceras HTTP incompletas, rutas internas públicas, colas sin aislamiento y configuraciones cacheadas con valores obsoletos.

## Impacto

- Exposición de variables de entorno, trazas y rutas internas.
- Acceso no autorizado a endpoints administrativos o de depuración.
- Robo de cookies o degradación de controles del navegador.
- Mayor superficie para ataques de fuerza bruta, XSS, CSRF o enumeración.

## Cómo ocurre en Laravel 13

```env
# .env de producción vulnerable
APP_ENV=local
APP_DEBUG=true
SESSION_SECURE_COOKIE=false
```

Tambien ocurre cuando se permite CORS para cualquier origen con credenciales:

```php
# config/cors.php vulnerable

'allowed_origins' => ['*'],
'supports_credentials' => true,
```

## Mitigación en Laravel 13

Configurar producción con valores cerrados y publicar solo lo necesario.

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://app.example.com
SESSION_SECURE_COOKIE=true
SESSION_HTTP_ONLY=true
SESSION_SAME_SITE=lax
```

Definir cabeceras de seguridad en middleware o en el servidor web:

```php
# SecurityHeadersMiddleware.php

public function handle(Request $request, Closure $next): Response
{
    $response = $next($request);

    $response->headers->set('X-Content-Type-Options', 'nosniff');
    $response->headers->set('X-Frame-Options', 'DENY');
    $response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
    $response->headers->set('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');
    $response->headers->set('Content-Security-Policy', "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'");

    return $response;
}
```

Optimizar y cachear configuración durante despliegue después de cargar las variables correctas:

```bash
php artisan optimize
```

Mantener activa la protección contra request forgery del grupo `web`. En Laravel 13, `PreventRequestForgery` combina verificación de origen con validación de token CSRF cuando corresponde:

```blade
<form method="POST" action="/profile">
    @csrf

    <button type="submit">Guardar</button>
</form>
```

Si una ruta debe excluirse, como un webhook externo, excluir solo el patrón necesario y validar la firma del proveedor:

```php
# bootstrap/app.php

->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'webhooks/stripe',
    ]);
})
```

## Checklist

- Mantener `APP_DEBUG=false` en producción.
- No versionar `.env`, llaves privadas ni tokens.
- Restringir CORS a origenes concretos.
- Usar `@csrf` en formularios y excluir solo webhooks verificados.
- Servir la app solo desde `public/`.
- Revisar permisos de `storage/` y `bootstrap/cache/` con mínimo privilegio.
- Desactivar o proteger Telescope, Horizon, Pulse y paneles internos en producción.

## Referencias

- [OWASP A02:2025 - Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/)
- [Laravel 13 Configuration](https://laravel.com/docs/13.x/configuration)
- [Laravel 13 CSRF Protection](https://laravel.com/docs/13.x/csrf)
- [Laravel 13 Deployment](https://laravel.com/docs/13.x/deployment)
