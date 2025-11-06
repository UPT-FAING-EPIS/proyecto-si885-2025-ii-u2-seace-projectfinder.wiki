# ⚙️ Documentación Técnica — SEACE ProjectFinder

Este documento describe la **arquitectura técnica**, la estructura de datos y los lineamientos de calidad y seguridad del sistema.

---

## 🧱 Arquitectura General

```mermaid
graph LR
    U[👤 Usuario] --> UI[🖥️ Interfaz de Usuario<br/>(React / Flutter Web)]
    UI --> API[🌐 API REST<br/>(Node.js)]
    API --> DB[(🗄️ Base de Datos<br/>(MySQL))]
```

- **Frontend:** interfaz web responsiva, navegación simple y mensajes claros.
- **Backend:** control de consultas, login, exportación de datos.
- **Base de Datos:** estructura relacional que almacena procesos de contratación, entidades, proveedores y categorías.

---

## 🗄️ Estructura de Base de Datos (Esquema)
- **tb_proceso**: ID, entidad, categoría, monto, fecha, estado.  
- **tb_categoria**: ID, nombre, descripción.  
- **tb_usuario**: ID, nombre, correo, rol, contraseña (hash + sal).  
- **tb_reporte**: ID, tipo, fecha_generación, formato.

---

## 🔒 Seguridad
- Encriptación de contraseñas (bcrypt + salt).
- Control de sesión con expiración automática.
- Cero almacenamiento de datos personales sensibles.
- Cumplimiento de:
  - Ley N° 29733 (Protección de Datos Personales)
  - Ley N° 30096 (Delitos Informáticos)
  - OWASP Top 10 (Buenas prácticas web)

---

## 🧩 API Endpoints (MVP)
| Método | Endpoint | Descripción |
|---------|-----------|-------------|
| `POST` | `/login` | Inicia sesión con credenciales válidas |
| `GET` | `/procesos` | Lista todos los procesos |
| `GET` | `/procesos/:categoria` | Filtra por categoría |
| `GET` | `/procesos/:id/export` | Exporta resultados a PDF/Excel |

---

## 🧪 Pruebas y Calidad
| Criterio | Meta |
|-----------|------|
| Tiempo de respuesta | < 2 segundos |
| Precisión de filtrado | ≥ 95% |
| Satisfacción del usuario | ≥ 80% |
| Tasa de fallos críticos | 0 en demo |

---

🧭 [Volver al inicio](./Home)

