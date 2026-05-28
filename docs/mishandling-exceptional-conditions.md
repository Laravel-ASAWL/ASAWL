# A10:2025 - Mishandling of Exceptional Conditions

## ¿Qué es?

**Mishandling of Exceptional Conditions** ocurre cuando errores, excepciones, timeouts, estados inesperados o fallos parciales se manejan de forma insegura. En Laravel 13 incluye mostrar trazas en producción, capturar excepciones y continuar como si nada, transacciones incompletas, reintentos de jobs no idempotentes, timeouts sin compensación y respuestas que filtran información interna.

## Impacto

- Exposición de stack traces, SQL, rutas internas o secretos.
- Corrupción de datos por operaciones parcialmente completadas.
- Duplicación de cobros, emails o movimientos por reintentos inseguros.
- Denegación de servicio por errores no controlados o loops de reintento.

## Cómo ocurre en Laravel 13

```php
# Vulnerable: oculta el fallo y deja estado inconsistente.
try {
    $order->markAsPaid();
    Mail::to($order->user)->send(new Receipt($order));
} catch (Throwable $e) {
    return back()->with('status', 'Pago procesado');
}
```

## Mitigación en Laravel 13

Usar transacciones, excepciones específicas, logging seguro y respuestas genéricas:

```php
DB::transaction(function () use ($order) {
    $order->markAsPaid();
    SendReceipt::dispatch($order)->afterCommit();
});
```

Controlar excepciones en `bootstrap/app.php` sin filtrar detalles:

```php
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions) {
    $exceptions->render(function (PaymentGatewayException $e) {
        report($e);

        return back()->withErrors([
            'payment' => 'No se pudo completar el pago. Intenta nuevamente.',
        ]);
    });
})
```

Para jobs, definir intentos, backoff y timeout de forma explicita:

```php
use Illuminate\Queue\Attributes\Backoff;
use Illuminate\Queue\Attributes\Timeout;
use Illuminate\Queue\Attributes\Tries;

#[Tries(3)]
#[Backoff([60, 300, 900])]
#[Timeout(120)]
class SyncInvoice
{
    // ...
}
```

## Checklist

- Mantener `APP_DEBUG=false` en producción.
- No capturar excepciones para ignorarlas.
- Usar transacciones en cambios de estado multi-paso.
- Hacer jobs y webhooks idempotentes.
- Definir timeouts, reintentos y backoff.
- Devolver mensajes genéricos al usuario y detalles solo a logs protegidos.

## Referencias

- [OWASP A10:2025 - Mishandling of Exceptional Conditions](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/)
- [Laravel 13 Error Handling](https://laravel.com/docs/13.x/errors)
- [Laravel 13 Queues](https://laravel.com/docs/13.x/queues)
- [Laravel 13 Database Transactions](https://laravel.com/docs/13.x/database#database-transactions)
