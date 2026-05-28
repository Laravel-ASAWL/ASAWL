# A05:2025 - Injection

## ¿Qué es?

**Injection** ocurre cuando datos no confiables se interpretan como comandos, consultas o código. En Laravel 13 incluye SQL injection, NoSQL/vector query injection, command injection, LDAP/HTTP header injection, template injection, XSS y abuso de prompts en funcionalidades de IA.

## Impacto

- Lectura, modificación o eliminación de datos.
- Ejecución de comandos en servidor.
- Robo de sesiones mediante XSS.
- Manipulación de respuestas de búsqueda semántica o agentes de IA.

## Cómo ocurre en Laravel 13

```php
# Vulnerable: interpolación directa en SQL.
$users = DB::select("SELECT * FROM users WHERE email = '$email'");
```

```php
# Vulnerable: salida HTML sin escape.
{!! $comment->body !!}
```

```php
# Vulnerable: comando construido con entrada del usuario.
Process::run('convert '.$request->input('file'));
```

## Mitigación en Laravel 13

Usar Eloquent, Query Builder o bindings parametrizados:

```php
$user = User::where('email', $validated['email'])->first();
```

```php
$users = DB::select(
    'SELECT * FROM users WHERE email = ?',
    [$validated['email']]
);
```

Escapar salida en Blade con `{{ }}` y reservar `{!! !!}` solo para HTML sanitizado por una librería confiable:

```blade
<p>{{ $comment->body }}</p>
```

Validar entradas con Form Requests:

```php
public function rules(): array
{
    return [
        'email' => ['required', 'email:rfc,dns'],
        'comment' => ['required', 'string', 'max:2000'],
    ];
}
```

Para procesos del sistema, evitar concatenar strings y usar APIs que separen argumentos cuando estén disponibles.

## Checklist

- No concatenar entrada de usuario en SQL, comandos, headers o plantillas.
- Usar `validated()` en lugar de `$request->all()`.
- Preferir `{{ }}` en Blade.
- Aplicar CSP restrictiva sin `unsafe-inline` por defecto.
- Validar tipo, formato, longitud y rangos antes de procesar.
- Revisar prompts, herramientas y salidas si se usa Laravel AI SDK.

## Referencias

- [OWASP A05:2025 - Injection](https://owasp.org/Top10/2025/A05_2025-Injection/)
- [Laravel 13 Database](https://laravel.com/docs/13.x/database)
- [Laravel 13 Query Builder](https://laravel.com/docs/13.x/queries)
- [Laravel 13 Blade](https://laravel.com/docs/13.x/blade)
- [Laravel 13 Validation](https://laravel.com/docs/13.x/validation)
