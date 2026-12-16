# Entorno base de Laravel y MySQL

Área/Categoría: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

## Equipo de trabajo

- [Jeremy Llerena](https://github.com/AlexGamerylo)

## Capturas / Demo

![Migraciones aplicadas y tablas creadas en MySQL](docs/screenshots/main.png)

## Funcionalidad

- [x] Instalación de Laravel 12 configurado con MySQL de XAMPP [Commit](https://github.com/AlexGamerylo/laravel-mysql-base/commit/a40a710)

## Tecnologías

`PHP 8.2` | `Laravel 12` | `MySQL`

## Ejecución

```bash
git clone https://github.com/AlexGamerylo/laravel-mysql-base.git
cd laravel-mysql-base
composer install
cp .env.example .env
php artisan key:generate
# crear la base de datos "laravel" en MySQL (XAMPP)
php artisan migrate
php artisan serve
```

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 11 |
| Issues/PRs fusionados | 3/3 issues · 4/4 PRs |
| Cobertura de pruebas | 0 % |
| Última actualización | 2026-12-16 |

## Retrospectiva y Aprendizajes

- **Habilidades desarrolladas:** instalar Laravel con Composer y conectarlo a MySQL.
- **Qué funcionó bien:** usar XAMPP como entorno local para PHP y la base de datos.
- **Qué se podría mejorar:** es solo la base del proyecto; las funciones se desarrollaron después en [panel-personas-laravel](https://github.com/AlexGamerylo/panel-personas-laravel).
- **Conceptos técnicos clave aplicados:** gestor de dependencias, configuración por entorno (`.env`) y migraciones.
