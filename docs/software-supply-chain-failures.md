# A03:2025 - Software Supply Chain Failures

## ¿Qué es?

**Software Supply Chain Failures** cubre riesgos derivados de dependencias, paquetes, artefactos de build, scripts de instalación, imágenes base, repositorios y servicios externos usados para construir o desplegar la aplicación. En Laravel 13 afecta tanto a paquetes Composer como a dependencias NPM/Bun, acciones CI/CD, contenedores y plugins de frontend.

## Impacto

- Ejecución de código malicioso durante `composer install` o `npm install`.
- Vulnerabilidades conocidas en dependencias directas o transitivas.
- Secuestro de paquetes, typosquatting o sustitución de artefactos.
- Despliegues no reproducibles o comprometidos.

## Cómo ocurre en Laravel 13

```bash
# Riesgoso si se ejecuta sin revisar cambios de lockfile ni advisories.
composer update
npm update
```

Actualizar sin revisar `composer.lock`, `package-lock.json`, `bun.lock` o advisories puede introducir versiones vulnerables o cambios incompatibles.

## Mitigación en Laravel 13

Instalar dependencias desde lockfiles en CI y producción:

```bash
composer install --no-dev --prefer-dist --no-interaction --optimize-autoloader
npm ci
```

Auditar dependencias regularmente:

```bash
composer audit
npm audit
```

Bloquear paquetes inseguros conocidos con advisories cuando sea compatible con el flujo del equipo:

```bash
composer require --dev roave/security-advisories:dev-latest
```

Usar Laravel Boost solo como dependencia de desarrollo y versionada con el proyecto si se usan agentes de IA:

```bash
composer require laravel/boost --dev
php artisan boost:install
```

## Checklist

- Revisar cambios en archivos lock en cada pull request.
- Ejecutar `composer audit` y auditoría NPM/Bun en CI.
- No ejecutar scripts de paquetes no confiables sin revisión.
- Mantener PHP, Composer, Node/Bun, imágenes Docker y extensiones actualizadas.
- Separar dependencias `require` y `require-dev`; no instalar dev packages en producción.
- Firmar o verificar artefactos críticos cuando el flujo lo permita.

## Referencias

- [OWASP A03:2025 - Software Supply Chain Failures](https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/)
- [Laravel 13 Installation](https://laravel.com/docs/13.x/installation)
- [Laravel 13 Release Notes](https://laravel.com/docs/13.x/releases)
