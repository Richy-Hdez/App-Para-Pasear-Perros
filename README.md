# 🐾 Patitas Felices - Aplicación Móvil de Paseo de Perros

> Proyecto académico para la gestión y seguridad en el paseo de mascotas.

## 📖 Descripción del Proyecto

**Patitas Felices** es una aplicación móvil tipo "Uber" diseñada para conectar a dueños de mascotas con paseadores certificados. El objetivo principal es ofrecer una plataforma segura donde los usuarios puedan solicitar paseos, comunicarse mediante un chat integrado y gestionar el perfil de sus mascotas.

Este proyecto fue desarrollado como parte de la evaluación final de la materia **Ingeniería de Pruebas**, enfocándose en la validación de calidad, pruebas unitarias y de sistema.

## 👥 Equipo de Desarrollo

**Instituto Politécnico Nacional - UPIICSA**

* **Hernández Aguirre Ricardo**
* **Monroy Muñoz Angel Yael**
* **Salazar Rocha Any Jennifer**

---

## 🚀 Funcionalidades Principales

La versión actual (v1.0 RC) incluye las siguientes características validadas:

### 👤 Gestión de Usuarios y Roles
* **Roles diferenciados:** Perfiles exclusivos para **Dueños** y **Paseadores**.
* **Edición de Perfil:** Actualización de datos personales.
* **Seguridad:** Recuperación de contraseña funcional.

### 🐕 Gestión de Paseos
* **Registro de Mascotas:** Ficha técnica con foto, nombre y comportamiento (Agresivo/Dócil).
* **Solicitud de Paseo:** Selección entre **Ruta Corta** y **Ruta Larga** (con precios diferenciados).
* **Gestión de Solicitudes:** El paseador puede **Aceptar** o **Rechazar** solicitudes entrantes.

### 🛡️ Reglas de Negocio y Seguridad
* **Control de Cupo:** El sistema bloquea automáticamente asignaciones si el paseador tiene **5 perros activos** (Límite máximo).
* **Comunicación:** **Chat en tiempo real** integrado entre dueño y paseador para envío de evidencia.
* **Feedback:** Sistema de calificación por estrellas (0 a 5) y encuesta de satisfacción.

---

## 🧪 Ingeniería de Pruebas

Este repositorio contiene la evidencia de la estrategia de pruebas aplicada al software bajo la metodología de Caja Negra.

### Resumen de Métricas
| Métrica | Resultado |
| :--- | :--- |
| **Cobertura de Pruebas** | 85% |
| **Tasa de Detección (DDP)** | 100% |
| **Casos Aprobados** | 10/12 |
| **Estado Final** | Aceptación Parcial (Prototipo) |

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Java / Kotlin (Android).
* **IDE:** Android Studio.
* **Backend / Base de Datos:** Firebase (Auth, Realtime Database/Firestore).
* **Mapas:** Google Maps SDK (Visualización).

---
---

## ⚠️ Estado Actual y Pendientes (To-Do)

Aunque el núcleo administrativo es funcional, se han documentado las siguientes mejoras para la versión 2.0:
* [ ] Automatización de alertas GPS (Geofencing) cuando el paseador sale de ruta.
* [ ] Integración de pasarela de pagos bancaria (actualmente simulada).

---
Copyright © 2025 - Proyecto Escolar UPIICSA
