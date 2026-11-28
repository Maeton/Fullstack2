# ERS - Huerto Hogar

**Asignatura:** DSY1104 - Desarrollo Fullstack II.  
**Versión:** 3.0 - Evaluación Final Transversal.  
**Integrantes:** Mateo Nogueira, Fernanda Viveros y Andeison Belandria.

## 1. Objetivo y propuesta

Desarrollar la tienda online **Huerto Hogar** (productos frescos de Paine) integrando un frontend en **React + Vite + Bootstrap 5** con un backend REST en **Spring Boot + H2 + JWT**, permitiendo navegar el catálogo, gestionar carrito y pedidos reales, autenticar usuarios con control de roles y administrar productos, usuarios y estados de órdenes.

## 2. Alcance

- **Frontend (`Fullstack2/huerto-hogar-react`):** Inicio, Catálogo, Nosotros, Carrito, Checkout, Compra Exitosa/Fallida, Mis Pedidos, Registro, Login, Panel Vendedor, Panel Admin y Sin Acceso.
- **Backend (`Fullstack2-Backend`):** API REST con 20 endpoints (`/api/auth`, `/api/productos`, `/api/pedidos`, `/api/usuarios`), documentación OpenAPI/Swagger, base de datos H2 con carga inicial en `data.sql` y seguridad JWT con refresh token.

## 3. Requisitos funcionales

| ID | Requisito y criterio de aceptación |
| --- | --- |
| RF-01 | Navegar entre todas las vistas mediante React Router y mostrar aviso ante rutas desconocidas o acceso denegado (`/sin-acceso`). |
| RF-02 | Mostrar bienvenida, video promocional, productos destacados desde la API y acceso al catálogo. |
| RF-03 | Listar productos activos desde `GET /api/productos` con nombre, imagen, descripción, stock y precio por kilo en CLP. |
| RF-04 | Gestionar carrito persistente en `localStorage` (`huerto_cart`), respetando stock disponible y límite de 5 kilos por producto. |
| RF-05 | Realizar checkout (`POST /api/pedidos`) con validación de datos de entrega, cálculo de totales en servidor y descuento transaccional de stock. |
| RF-06 | Consultar historial de pedidos del cliente autenticado (`GET /api/pedidos/mis-pedidos`) con detalle e ítems. |
| RF-07 | Registrar clientes (`POST /api/auth/register`, rol `CLIENTE` forzado en backend) e iniciar sesión (`POST /api/auth/login`) validando tipo de cuenta. |
| RF-08 | Mantener sesión persistente con access token (15 min), renovación automática (`POST /api/auth/refresh`) y cierre de sesión (`POST /api/auth/logout`). |
| RF-09 | Restringir rutas en frontend (`RutaProtegida`) y endpoints en backend (`@PreAuthorize`) según rol: `CLIENTE`, `VENDEDOR` y `ADMIN`. |
| RF-10 | Permitir al `ADMIN` gestionar usuarios (`/api/usuarios`), productos (`/api/productos`) y estados de pedidos (`PATCH /api/pedidos/{id}/estado`), y al `VENDEDOR` consultar catálogo y órdenes. |

## 4. Reglas y validaciones

- El registro público siempre asigna el rol `CLIENTE`. Los roles `VENDEDOR` y `ADMIN` solo los asigna un `ADMIN`.
- Los subtotales, totales y descuento de stock se calculan y validan en el backend de forma transaccional (error `422` si falta stock).
- Validaciones en formularios con mensajes accesibles y foco en errores: nombre (mín. 3 caracteres), correo válido, contraseña (mín. 6 caracteres), teléfono (`+56` + 9 dígitos) y dirección (mín. 5 caracteres).

## 5. Requisitos no funcionales

| ID | Requisito |
| --- | --- |
| RNF-01 | Arquitectura modular en React (páginas, componentes, contexto, hooks, cliente HTTP) y en Spring Boot (controller, service, repository, model, dto, security). |
| RNF-02 | Diseño responsivo con Bootstrap 5 adaptable a celular, tablet y escritorio. |
| RNF-03 | Interfaz en español, moneda CLP, etiquetas asociadas y mensajes de error accesibles. |
| RNF-04 | Autenticación stateless con JWT, contraseñas cifradas con BCrypt y CORS configurado para el frontend. |
| RNF-05 | Pruebas unitarias en frontend con Vitest y React Testing Library (35 pruebas en 7 archivos) y verificación de endpoints en backend (JUnit, smoke test y endpoints test). |
| RNF-06 | Documentación de APIs expuesta en Swagger UI (`/swagger-ui.html`) y documentos entregables en `docs/`. |

## 6. Verificación y ejecución

- **Backend:** `.\mvnw.cmd test` (JUnit), `.\scripts\smoke-test.ps1` (21 verificaciones) y `.\scripts\endpoints-test.ps1` (51 verificaciones).
- **Frontend:** `npm.cmd run lint`, `npm.cmd test` (35/35 pruebas aprobadas), `npm.cmd run test:coverage` y `npm.cmd run build`.
