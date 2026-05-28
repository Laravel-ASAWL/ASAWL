# A08:2025 - Software or Data Integrity Failures

## ¿Qué es?

**Software or Data Integrity Failures** ocurre cuando la aplicación confía en código, datos, actualizaciones, archivos o procesos que no han sido verificados. En Laravel 13 incluye webhooks sin firma, cargas de archivos sin validación, jobs manipulables, deserialización insegura, CI/CD sin controles, migraciones no revisadas y datos generados por IA aceptados sin validación.

## Impacto

- Ejecución de acciones falsas mediante webhooks fabricados.
- Alteración de datos críticos o estados de negocio.
- Despliegue de código no autorizado.
- Procesamiento de archivos maliciosos.

## Cómo ocurre en Laravel 13

```php
# Vulnerable: webhook aceptado sin verificar firma.
Route::post('/webhooks/payment', function (Request $request) {
    Order::where('id', $request->input('order_id'))->update([
        'status' => 'paid',
    ]);
});
```

## Mitigación en Laravel 13

Verificar firma, origen, idempotencia y esquema antes de modificar estado:

```php
Route::post('/webhooks/payment', function (PaymentWebhookRequest $request) {
    abort_unless($request->hasValidSignature(), 403);

    DB::transaction(function () use ($request) {
        $event = WebhookEvent::firstOrCreate([
            'provider_event_id' => $request->input('id'),
        ]);

        if (! $event->wasRecentlyCreated) {
            return;
        }

        Order::whereKey($request->input('data.order_id'))
            ->where('status', 'pending')
            ->update(['status' => 'paid']);
    });
});
```

Para archivos, validar tipo, tamaño y almacenar fuera de rutas ejecutables:

```php
$path = $request->validate([
    'invoice' => ['required', 'file', 'mimes:pdf', 'max:5120'],
])['invoice']->store('invoices', 'private');
```

## Checklist

- Verificar firmas de webhooks y URLs firmadas.
- Hacer operaciones críticas idempotentes.
- Validar estructura y tipo de datos antes de persistir.
- Guardar archivos subidos en discos no públicos por defecto.
- Proteger pipelines CI/CD con revisiones, permisos mínimos y secretos seguros.
- Validar salidas de IA antes de ejecutar acciones o actualizar datos.

## Referencias

- [OWASP A08:2025 - Software or Data Integrity Failures](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/)
- [Laravel 13 URLs - Signed URLs](https://laravel.com/docs/13.x/urls#signed-urls)
- [Laravel 13 File Storage](https://laravel.com/docs/13.x/filesystem)
- [Laravel 13 Validation](https://laravel.com/docs/13.x/validation)
