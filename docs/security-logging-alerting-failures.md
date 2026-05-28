# A09:2025 - Security Logging and Alerting Failures

## ¿Qué es?

**Security Logging and Alerting Failures** ocurre cuando la aplicación no registra eventos de seguridad suficientes, no genera alertas útiles o no permite investigar incidentes. En Laravel 13 incluye logs sin contexto, eventos sensibles sin auditoría, errores críticos ignorados, falta de correlación entre requests y jobs, y exposición accidental de datos sensibles en logs.

## Impacto

- Ataques no detectados durante largos periodos.
- Investigaciones incompletas por falta de trazabilidad.
- Incumplimiento de requisitos regulatorios.
- Respuesta tardía ante abuso, fraude o fuga de datos.

## Cómo ocurre en Laravel 13

```php
# Insuficiente: no registra contexto útil ni eventos de seguridad.
Log::info('Login failed');
```

Tambien es riesgoso registrar payloads completos:

```php
# Vulnerable: puede incluir contraseñas o tokens.
Log::debug($request->all());
```

## Mitigación en Laravel 13

Registrar eventos de seguridad con contexto mínimo y sin secretos:

```php
Log::warning('authentication.failed', [
    'email_hash' => hash('sha256', Str::lower($request->input('email'))),
    'ip' => $request->ip(),
    'user_agent' => substr((string) $request->userAgent(), 0, 255),
]);
```

Configurar canales según criticidad y enviar alertas a sistemas externos:

```php
# config/logging.php

'security' => [
    'driver' => 'daily',
    'path' => storage_path('logs/security.log'),
    'level' => 'warning',
    'days' => 30,
],
```

Usar Telescope, Pulse, Horizon o Nightwatch según entorno y requisitos, protegiendo sus accesos.

## Checklist

- Registrar logins fallidos, bloqueos, cambios de permisos y acciones administrativas.
- No registrar contraseñas, tokens, tarjetas ni secretos.
- Correlacionar logs de HTTP, jobs, colas y comandos.
- Configurar alertas para picos de errores, accesos denegados y cambios críticos.
- Proteger el acceso a logs y definir retención.
- Probar que los eventos de seguridad realmente se generan.

## Referencias

- [OWASP A09:2025 - Security Logging and Alerting Failures](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/)
- [Laravel 13 Logging](https://laravel.com/docs/13.x/logging)
- [Laravel 13 Telescope](https://laravel.com/docs/13.x/telescope)
- [Laravel 13 Pulse](https://laravel.com/docs/13.x/pulse)
