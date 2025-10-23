# 🏥 Hospital El Carmen — Telemedicine Platform / Plataforma de Telemedicina

> 🇬🇧 English version below — Versión en español más abajo ⬇️

---

## 🇬🇧 English Version

### 🧩 Context

During the COVID-19 pandemic, Hospital El Carmen needed a secure telemedicine platform to connect patients and healthcare professionals remotely.

As a **Senior Developer**, I participated in designing and implementing a **scalable, containerized solution** for remote consultations, appointment scheduling, and clinical data management.

### 🎯 Objective

Provide a reliable and user-friendly telemedicine system to enable online consultations between doctors and patients.

### ⚙️ Tech Stack

| Layer                    | Technology                                            |
| ------------------------ | ----------------------------------------------------- |
| **Backend**              | Laravel 7                                             |
| **Frontend**             | Angular 9                                             |
| **Database**             | PostgreSQL                                            |
| **Video Calls**          | [Jitsi Meet](https://jitsi.org/) integration (WebRTC) |
| **Infrastructure**       | Docker (Frontend + Backend containers), Nginx         |
| **Version Control / CI** | GitLab                                                |

### 🚀 Key Achievements

* Integrated **Jitsi Meet** for real-time WebRTC video sessions.
* Built a **secure appointment scheduling** module for doctors and patients.
* Developed the **clinical session recording** workflow within the system.
* Implemented RESTful APIs connecting the Angular frontend and Laravel backend.
* Deployed the **entire stack using Docker** for consistent environments and simplified updates.
* Scaled the platform to serve **30 000 + users** reliably.

### 🧱 Architecture Overview

```text
[ Patient Browser ]
        │
        ▼
[ Angular 9 (Docker) ]  →  [ Nginx ]
        │
        ▼
[ Laravel 7 API (Docker) ]  →  [ PostgreSQL DB ]
        │
        └──→ [ Jitsi Meet Service (WebRTC) ]
```

### 🧪 Engineering Practices

* Modular architecture (Service + Repository pattern)
* Request validation and unit testing in Laravel
* Docker Compose for multi-container orchestration
* CI/CD pipelines via GitLab CI

### 🧾 Impact

* Enabled continuous healthcare access during lockdown.
* Supported more than 30 000 successful teleconsultations.

---

## 🇪🇸 Versión en Español

### 🧩 Contexto

Durante la pandemia de COVID-19, el Hospital El Carmen necesitaba una plataforma de telemedicina segura que conectara a pacientes y profesionales de la salud de forma remota.

Como **Desarrollador Senior**, participé en el diseño e implementación de una solución escalable y dockerizada para consultas médicas virtuales, agendamiento y registro de atenciones clínicas.

### 🎯 Objetivo

Proporcionar un sistema de telemedicina confiable y fácil de usar que permita consultas en línea entre pacientes y médicos.

### ⚙️ Stack Tecnológico

| Capa                          | Tecnología                                                |
| ----------------------------- | --------------------------------------------------------- |
| **Backend**                   | Laravel 7                                                 |
| **Frontend**                  | Angular 9                                                 |
| **Base de Datos**             | PostgreSQL                                                |
| **Videollamadas**             | Integración con [Jitsi Meet](https://jitsi.org/) (WebRTC) |
| **Infraestructura**           | Docker (Frontend + Backend contenedorizados), Nginx       |
| **Control de versiones / CI** | GitLab                                                    |

### 🚀 Logros Claves

* Integración de **Jitsi Meet** para videollamadas en tiempo real (WebRTC).
* Implementación de un **sistema de agendamiento seguro** para pacientes y profesionales.
* Desarrollo del módulo de **registro de atenciones clínicas** dentro de la plataforma.
* API RESTful entre frontend Angular y backend Laravel usando PostgreSQL.
* Despliegue completo mediante **Docker**, simplificando mantenimiento y actualizaciones.
* Escalabilidad comprobada con más de **30 000 usuarios activos**.

### 🧱 Arquitectura General

```text
[ Navegador Paciente ]
        │
        ▼
[ Angular 9 (Docker) ]  →  [ Nginx ]
        │
        ▼
[ Laravel 7 API (Docker) ]  →  [ PostgreSQL ]
        │
        └──→ [ Servicio Jitsi Meet (WebRTC) ]
```

### 🧪 Buenas Prácticas

* Arquitectura modular (Service + Repository).
* Validaciones y pruebas unitarias en Laravel.
* Orquestación de contenedores con Docker Compose.
* CI/CD automatizado con GitLab CI.

### 🧽 Impacto

* Acceso continuo a la salud durante la pandemia.
* Más de **30 000 teleconsultas** realizadas exitosamente.

---

## 👨‍💻 Author

**Rodrigo Guerra Cortés**
Full Stack Developer — Chile 🇨🇱
📧 [rguerracortes@gmail.com](mailto:rguerracortes@gmail.com)
🌐 [LinkedIn](https://linkedin.com/in/rodrigoguerracortes)

---

## 🧪 License

This documentation is part of Rodrigo Guerra’s professional portfolio.
The source code of the original Hospital El Carmen system is private and owned by the institution.
