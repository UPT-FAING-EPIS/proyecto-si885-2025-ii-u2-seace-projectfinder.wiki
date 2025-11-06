# ⚙️ Documentación Técnica — SEACE ProjectFinder

Este documento describe la **arquitectura técnica**, la estructura de datos y los lineamientos de calidad y seguridad del sistema.

---

## 🧱 Arquitectura General
´´´mermaid
graph LR
    U[👤 Usuario] --> UI[🖥️ Interfaz de Usuario<br/>(React / Flutter Web)]
    UI --> API[🌐 API REST<br/>(Node.js)]
    API --> DB[(🗄️ Base de Datos<br/>(MySQL))]
