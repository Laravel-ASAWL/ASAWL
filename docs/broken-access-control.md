# A01:2025 - Broken Access Control

## ¿Qué es?

**Broken Access Control** ocurre cuando una aplicación permite que un usuario acceda, modifique o elimine recursos fuera de sus permisos. En Laravel 13 suele aparecer por rutas protegidas solo en la interfaz, consultas sin limitar por propietario, policies incompletas, endpoints API sin scopes adecuados o validaciones de rol hechas con parámetros controlables por el cliente.

## Impacto

- Lectura o modificación de datos de otros usuarios.
- Escalamiento de privilegios a funciones administrativas.
- Acceso directo a objetos internos mediante IDs predecibles.
- Ejecución de acciones sensibles sin autorización de negocio.

## Cómo ocurre en Laravel 13

```php
# PostController.php

public function update(Request $request, Post $post)
{
    // Vulnerable: cualquier usuario autenticado podria actualizar cualquier post.
    $post->update($request->all());

    return redirect()->route('posts.show', $post);
}
```

El problema no es el route model binding, sino asumir que autenticar equivale a autorizar. También es común exponer acciones administrativas bajo `auth` sin verificar capacidades específicas.

## Mitigación en Laravel 13

Usar policies, gates, middleware y consultas restringidas al usuario autenticado. La autorización debe ejecutarse en el servidor para cada acción sensible.

```php
# PostPolicy.php

public function update(User $user, Post $post): bool
{
    return $post->user_id === $user->id;
}
```

```php
# PostController.php

use Illuminate\Routing\Attributes\Controllers\Authorize;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class PostController
{
    #[Authorize('update', 'post')]
    public function update(UpdatePostRequest $request, Post $post)
    {
        $post->update($request->validated());

        return redirect()->route('posts.show', $post);
    }
}
```

Para listados y búsquedas, filtrar por propietario o por alcance permitido:

```php
$posts = $request->user()
    ->posts()
    ->latest()
    ->paginate();
```

## Checklist

- Proteger rutas con `auth`, `verified` y middleware de rol cuando corresponda.
- Usar policies o gates para acciones sobre modelos.
- No confiar en campos como `role`, `user_id` o `is_admin` enviados por el cliente.
- Validar autorización en controladores, jobs, comandos y endpoints API.
- Escribir pruebas HTTP para acceso permitido, denegado y objetos de otros usuarios.

## Referencias

- [OWASP A01:2025 - Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/)
- [Laravel 13 Authorization](https://laravel.com/docs/13.x/authorization)
- [Laravel 13 Controllers - Authorization Attributes](https://laravel.com/docs/13.x/controllers#authorization-attributes)
