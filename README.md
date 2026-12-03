# Control de inventario
Este programa genera un inventario apartir de las entradas de mercancia del negocio, las salidas que equivalen a las ventas y es versatil para cualquier negocio

# Uso de inteligencia artificial.
para la elaboración de este proyecto se utilizó la plataforma de deepsek como promt principal se utilizó: 
 (Actúa como un desarrollador senior en Python especializado en sistemas ERP y gestión de inventarios.

Necesito que desarrolles un sistema de gestión de inventarios con las siguientes características:

1. Contexto del negocio:
- Tipo de negocio: [tienda de calzado / refaccionaria / papelería/ aluminio/ ferreteria](Que se adapte a cualquier negocio y se pueda editar)
- Datos por producto: [código del producto, nombre, talla/variante, costo, precio de venta, stock actual, stock mínimo]

2. Stack técnico:
- Lenguaje: Python 3.11+
- Base de datos: [Ej. SQLite con sqlite3 / PostgreSQL / archivo CSV]
- Interfaz: [Ej. consola / interfaz web con Streamlit / app de escritorio con Tkinter]

3. Funcionalidades requeridas:
- CRUD completo de productos (agregar, consultar, editar, eliminar).
- Registro de movimientos (entradas por compra y salidas por venta, descontando stock automáticamente).
- Alertas cuando un producto baje de su stock mínimo.
- Reporte de valoración total del inventario y exportación a Excel (.xlsx).
- Tarjetas de almacén
- Funcionalidad de UEPS/PEPS

4. Reglas y restricciones:
- No permitir salidas de stock mayores a la existencia actual.
- Validar que precios y cantidades sean números positivos.
- Manejar errores con mensajes claros para el usuario.

5. Formato de entrega:
- Entrega el código dividido por archivos (ej. database.py, models.py, main.py).
- Incluye los comandos exactos para instalar las librerías necesarias y ejecutar el proyecto paso a paso.      -Incluye también un entorno virtual)

## Enlaces del proyecto

- [Abrir la aplicación en Streamlit](https://controldeinventario-ppq5t6y2xiwcxz7cggqdra.streamlit.app/)
- [Ver el repositorio en GitHub](https://github.com/natalyalamor-sudo/Control_de_inventario.git)
