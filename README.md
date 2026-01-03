# BackendCitasIA

## 📌 Descripción

**BackendCitasIA** es un proyecto educativo–profesional cuyo objetivo es aplicar buenas prácticas de desarrollo backend con **ASP.NET Core**, autenticación **JWT**, y un frontend móvil en **Flutter**, sin usar Docker, priorizando arquitectura, seguridad y dominio del negocio.

---

## 🧱 Arquitectura General (Sin Docker)

### 🔹 Backend

* **ASP.NET Core Web API**
* **Autenticación JWT**
* **Arquitectura limpia (Clean Architecture)**
* **Entity Framework Core**
* Base de datos: SQL Server / SQLite / PostgreSQL

### 🔹 Frontend

* **Flutter** (App móvil)
* **Angular** (Aplicación Web)
* Consumo de API REST vía HTTP
* Autenticación mediante JWT
* Almacenamiento seguro de token JWT

---

## 🗂️ Estructura del Proyecto (.NET)

```
BackendCitasIA/
│
├─ BackendCitasIA.Api
│   ├─ Controllers
│   ├─ Middleware
│   ├─ Program.cs
│
├─ BackendCitasIA.Application
│   ├─ DTOs
│   ├─ Services
│   └─ Interfaces
│
├─ BackendCitasIA.Domain
│   ├─ Entities
│   └─ Enums
│
├─ BackendCitasIA.Infrastructure
│   ├─ Data
│   ├─ Repositories
│   └─ Auth
```

✔ Modular
✔ Escalable
✔ Fácil de convertir a microservicios

---

## 🔐 Autenticación JWT

### Flujo de Autenticación

1. Flutter envía credenciales a `/auth/login`
2. API valida el usuario
3. API genera un **JWT**
4. Flutter guarda el token
5. Flutter consume endpoints protegidos enviando el token

### Header de Autorización

```
Authorization: Bearer eyJhbGciOiJIUzI1...
```

---

## 🧠 Conceptos Clave Aprendidos

* Claims
* Roles
* Policies
* Middleware de autorización
* Hash de contraseñas
* Buenas prácticas de seguridad

> Estos conceptos son más valiosos que Docker para un proyecto de base sólida.

---

## 🧪 Tecnologías Backend

* `Microsoft.AspNetCore.Authentication.JwtBearer`
* `System.IdentityModel.Tokens.Jwt`
* `BCrypt.Net-Next`
* `EntityFrameworkCore`

---

## 📱 Flutter – Manejo de JWT

### Paquetes Recomendados

* `http` o `dio`
* `flutter_secure_storage`

### Ejemplo de Header

```dart
headers: {
  'Authorization': 'Bearer $token',
  'Content-Type': 'application/json'
}
```

---

## 🌐 Angular – Aplicación Web

La aplicación web permite a los usuarios acceder al sistema desde el navegador, gestionando citas y autenticación contra el mismo backend.

### Tecnologías

* Angular 17+
* TypeScript
* Angular Material o Bootstrap
* RxJS
* JWT

### Funcionalidades

* Login y registro
* Gestión de citas
* Perfil de usuario
* Consumo de microservicios REST

### Seguridad

* JWT almacenado en `localStorage`
* Interceptor HTTP para adjuntar token
* Guards para proteger rutas

### Estructura Angular

```
src/
 ├── app/
 │   ├── core/
 │   │   ├── interceptors
 │   │   ├── guards
 │   ├── auth/
 │   ├── citas/
 │   ├── shared/
 │   ├── app-routing.module.ts
 │   └── app.module.ts
 └── environments/
```

### Flujo de Autenticación Web

1. Usuario inicia sesión
2. Backend valida credenciales
3. Se devuelve JWT
4. Angular guarda el token
5. Interceptor adjunta el token en cada request

---

dart
headers: {
'Authorization': 'Bearer $token',
'Content-Type': 'application/json'
}

```

---

## 🏆 Justificación Técnica (Sin Docker)

> Se prioriza el aprendizaje de dominio, seguridad y arquitectura limpia antes de la infraestructura.

Esto demuestra **criterio técnico**, enfoque profesional y bases sólidas.

---

## 🔜 Roadmap de Desarrollo

1. Crear solución .NET
2. Crear entidad Usuario
3. Registro y Login
4. JWT funcional
5. Proteger endpoints
6. Conectar Flutter

---

## 🚀 Objetivo Final

Construir una aplicación completa con backend seguro y frontend móvil, aplicando buenas prácticas reales de la industria.

---

**Autor:** xeduark  
**Proyecto:** BackendCitasIA

```
