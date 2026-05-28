# A06:2025 - Insecure Design

## ¿Qué es?

**Insecure Design** se refiere a fallos de seguridad originados en decisiones de arquitectura, reglas de negocio o flujos funcionales, no solo en bugs de implementación. En Laravel 13 puede verse en recuperación de contraseña sin límites, aprobaciones sin doble control, permisos modelados de forma ambigua, subida de archivos sin estrategia de aislamiento o funcionalidades de IA sin restricciones de herramientas y datos.

## Impacto

- Abuso de flujos de negocio aún cuando el código no tenga errores sintácticos.
- Fraude, escalamiento de privilegios o exposición de datos.
- Controles imposibles de aplicar de forma consistente por mala arquitectura.
- Costos altos para corregir seguridad después de construido el producto.

## Cómo ocurre en Laravel 13

```php
# Diseño inseguro: cancelar una orden solo por ID y sin regla de estado.
public function cancel(Order $order)
{
    $order->update(['status' => 'cancelled']);
}
```

Aunque se agregue `auth`, el flujo sigue siendo inseguro si no define quién puede cancelar, en qué estados, con qué límites y qué eventos deben registrarse.

## Mitigación en Laravel 13

Modelar reglas de negocio explícitas en servicios, policies y validaciones de estado:

```php
public function cancel(User $user, Order $order): void
{
    Gate::authorize('cancel', $order);

    if (! $order->isCancellable()) {
        throw ValidationException::withMessages([
            'order' => 'La orden no puede cancelarse en su estado actual.',
        ]);
    }

    $order->forceFill(['status' => 'cancelled'])->save();
}
```

Usar rate limiting para flujos abusables:

```php
RateLimiter::for('password-reset', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip());
});
```

## Checklist

- Hacer threat modeling antes de construir funcionalidades críticas.
- Definir invariantes de negocio y estados válidos.
- Centralizar reglas sensibles en policies, servicios o acciones específicas.
- Incluir pruebas de abuso, no solo pruebas de camino feliz.
- Aplicar rate limiting, auditoría y doble aprobación donde corresponda.
- Revisar diseño de herramientas y permisos si se integran agentes de IA.

## Referencias

- [OWASP A06:2025 - Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/)
- [Laravel 13 Authorization](https://laravel.com/docs/13.x/authorization)
- [Laravel 13 Rate Limiting](https://laravel.com/docs/13.x/rate-limiting)
- [Laravel 13 Testing](https://laravel.com/docs/13.x/testing)
