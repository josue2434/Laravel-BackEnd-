

# Numeriq Formularios Backend 📚

API RESTful para la gestión de formularios educativos, exámenes y actividades prácticas desarrollada con **Laravel 11**.

## 🚀 Características

- Sistema de autenticación con Laravel Sanctum
- Gestión de roles: SuperusuarioDocente, Docente y Alumno
- Actividades educativas: Exámenes y Prácticas
- Banco de preguntas con filtros
- Sistema de calificaciones automático

## 📋 Requisitos del Sistema

- **PHP >= 8.2** (requerido para Laravel 11)
- **Composer** (gestor de dependencias PHP)
- **MySQL/MariaDB** (desarrollado con MariaDB, compatible con MySQL)

## ⚡ Instalación

### 1. Clonar y configurar
```bash
git clone https://github.com/tu-usuario/numeriq-formularios-backend.git
cd numeriq-formularios-backend
composer install
```

### 1.5 Copia el contenido del archivo `.env.example` y crea un `.env`

### 2. Configurar base de datos
Edita el archivo `.env` con tus credenciales de MySQL/MariaDB:
```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=formulariodb
DB_USERNAME=root
DB_PASSWORD=tu_contraseña
```

### 3. Configurar Laravel 11
```bash
# OBLIGATORIO - Instala Sanctum
php artisan install:api

# Crear enlace de archivos
php artisan storage:link

# Ejecutar migraciones CON seeders para base sólida
php artisan migrate --seed
```

### 4. Iniciar servidor
```bash
php artisan serve
```

## 👥 Roles del Sistema

- **SuperusuarioDocente**: Administración completa
- **Docente**: Gestión de cursos, preguntas y actividades
- **Alumno**: Acceso a cursos y realización de actividades

## 🗄️ Base de Datos

- **Desarrollado con**: MariaDB
- **Compatible con**: MySQL 8.0+
- **Conexión**: Utiliza driver `mysql` de Laravel
- **Seeders incluidos**: Ejecutar con `--seed` para datos de prueba

## ⚠️ Notas Importantes

- **Laravel 11**: Requiere PHP 8.2+ y ejecutar `php artisan install:api`
- **Migraciones**: Usar `php artisan migrate --seed` para datos base
- **Storage**: Ejecutar `php artisan storage:link` para crear el enlace simbolico
- **Imagen por defecto**: Incluida en `storage/app/public/images/`

## 🏗️ Arquitectura

- **Framework**: Laravel 11
- **Autenticación**: Laravel Sanctum
- **Base de datos**: MariaDB/MySQL con seeders
- **Estructura**: Controladores organizados por funcionalidad
- **Roles**: Sistema completo implementado

##  🌱 Seeders 

Los seeders proporcionan:
- Usuarios de ejemplo para cada rol
- Cursos y especialidades base
- Preguntas categorizadas
- Temas
- Asignaturas

Los seeders proporcionan datos de prueba para comenzar a trabajar inmediatamente.
