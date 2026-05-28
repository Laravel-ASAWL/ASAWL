# Metodología de Análisis de Seguridad de Aplicaciones Web Laravel - ASAWL

**(OWASP Top 10:2025 y Laravel 13)**

ASAWL es una metodología de análisis de seguridad para aplicaciones web construidas con Laravel. Esta versión actualiza el enfoque del repositorio al **OWASP Top 10:2025** y a las capacidades de **Laravel 13**, incluyendo PHP 8.3+, middleware moderno, validación con Form Requests, autorización con policies y atributos, protección CSRF formalizada como `PreventRequestForgery`, gestión de dependencias y controles para errores, registros y cadena de suministro.

El objetivo es servir como guía práctica para identificar, evaluar y mitigar los riesgos más críticos en aplicaciones Laravel actuales. Cada documento mantiene una estructura común: descripción del riesgo, impacto, escenarios habituales en Laravel 13 y controles recomendados.

## OWASP Top 10:2025 aplicado a Laravel 13

1. [A01:2025 - Broken Access Control](./docs/broken-access-control.md)
2. [A02:2025 - Security Misconfiguration](./docs/security-misconfiguration.md)
3. [A03:2025 - Software Supply Chain Failures](./docs/software-supply-chain-failures.md)
4. [A04:2025 - Cryptographic Failures](./docs/cryptographic-failures.md)
5. [A05:2025 - Injection](./docs/injection.md)
6. [A06:2025 - Insecure Design](./docs/insecure-design.md)
7. [A07:2025 - Authentication Failures](./docs/authentication-failures.md)
8. [A08:2025 - Software or Data Integrity Failures](./docs/software-data-integrity-failures.md)
9. [A09:2025 - Security Logging and Alerting Failures](./docs/security-logging-alerting-failures.md)
10. [A10:2025 - Mishandling of Exceptional Conditions](./docs/mishandling-exceptional-conditions.md)

## Referencias base

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [Laravel 13.x Documentation](https://laravel.com/docs/13.x)
- [Laravel 13.x Release Notes](https://laravel.com/docs/13.x/releases)
