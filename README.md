# 🧪 Generador de Datos de Prueba – WebPlantas

Este módulo (`test_data.py`) permite **generar y eliminar datos de prueba** en el sistema **WebPlantas**, con el fin de poblar el *dashboard* con pedidos simulados para análisis o demostración.

## 📂 Ubicación
`Backend/webplantas/views/test_data.py`

## ⚙️ Funcionalidad

- **POST** → Genera pedidos de prueba de los últimos 7 días.  
  Cada pedido incluye datos aleatorios de usuario, productos, municipio y estado.  
- **DELETE** → Elimina todos los pedidos de prueba creados por el generador.

## 🔐 Permisos
Solo accesible para usuarios con rol **Personal de Vivero o Administrador**  
(`EsPersonalViveroOAdmin`).

## 🧩 Dependencias principales
- Django REST Framework
- Django ORM
- Models: `Pedido`, `DetallePedido`, `Usuario`, `CatalogoPilon`, `Municipio`, `HistorialEstadoPedido`

## 🚀 Uso
Ejecutar desde un cliente API (como Postman):
POST /api/test-data/
DELETE /api/test-data/


El endpoint creará o eliminará pedidos de prueba de forma transaccional y segura.

---

📘 *Autor:* Equipo QA Douglas Ortega / Desarrollo WebPlantas Douglas Ortega
📅 *Propósito:* Poblar entorno de pruebas con datos realistas para dashboards.
