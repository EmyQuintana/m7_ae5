# M7_AE5 - Gestión Avanzada de Productos con Django

Este proyecto es una aplicación web desarrollada en **Django** que demuestra el uso avanzado de bases de datos. Incluye ejemplos de consultas con el ORM, SQL crudo (`raw`), optimización con índices, uso de cursores y llamadas a procedimientos almacenados en MySQL.

Además, cuenta con una interfaz personalizada con diseño "Amarillo Banana" y un footer responsivo (sticky footer).

## 📋 Características del Proyecto

El sistema resuelve los siguientes requerimientos técnicos:

1.  **Consultas ORM Básicas:** Recuperación de todos los registros.
2.  **Filtrado Avanzado:** Productos con precio > 50, nombres que inician con 'A', etc.
3.  **SQL Directo (Raw):** Ejecución de sentencias SQL nativas mapeadas a modelos.
4.  **Optimización:** Uso de `defer()` para exclusión de campos pesados.
5.  **Anotaciones:** Cálculos en base de datos (Ej: Precio + IVA) usando `ExpressionWrapper`.
6.  **Seguridad:** Consultas parametrizadas para prevenir Inyección SQL.
7.  **Rendimiento:** Implementación de índices (`db_index=True`) en el modelo.
8.  **Base de Datos Nativa:** Uso de `connection.cursor()` para operaciones directas (`UPDATE`, `SELECT`).
9.  **Procedimientos Almacenados:** Invocación de `Stored Procedures` de MySQL desde Django.

## 🛠️ Requisitos Previos

* Python 3.10+
* MySQL Server 

📜 Guía de Ejecución de Consultas (Cheat Sheet)
Para ejecutar estas pruebas, abre tu terminal en la carpeta del proyecto y corre:

python manage.py shell

0. Configuración Inicial (Obligatorio)
Ejecuta esto primero para importar las herramientas necesarias.

Python

from productos.models import Producto
from django.db.models import F, ExpressionWrapper, DecimalField
from django.db import connection
1. Filtros con ORM (Punto 2)
Recupera registros usando criterios específicos de Django.

Python

print("--- FILTROS ORM ---")
# Precio mayor a 50
print("> Caros (>50):", Producto.objects.filter(precio__gt=50))
# Nombre empieza con 'A'
print("> Con 'A':", Producto.objects.filter(nombre__startswith='A'))
# Disponibles
print("> Disponibles:", Producto.objects.filter(disponible=True))
2. SQL Directo raw() (Punto 3 y 4)
Ejecuta SQL nativo y mapea los resultados automáticamente al modelo Producto.

Python

print("\n--- SQL RAW ---")
# Consulta SQL estándar
raw_qs = Producto.objects.raw("SELECT * FROM productos_producto WHERE precio < 100")
for p in raw_qs:
    print(f"{p.nombre}: ${p.precio}")
3. Optimización con defer() (Punto 6)
Ahorra memoria excluyendo campos pesados (ej. disponible) hasta que se necesiten.

Python

print("\n--- DEFER (Exclusión) ---")
# El campo 'disponible' no se carga en la consulta inicial
prod = Producto.objects.defer('disponible').first()
print(f"Producto cargado: {prod.nombre}") 
# Al acceder a prod.disponible, Django hará una segunda consulta automáticamente.
4. Anotaciones y Cálculos (Punto 7)
Calcula campos nuevos (ej. Impuesto) directamente en la base de datos.

Python

print("\n--- ANOTACIONES ---")
# Crea un campo virtual 'precio_final' con el 16% agregado
qs = Producto.objects.annotate(
    precio_final=ExpressionWrapper(
        F('precio') * 1.16,
        output_field=DecimalField(max_digits=10, decimal_places=2)
    )
)
for p in qs:
    print(f"{p.nombre} - Base: ${p.precio} | Total: ${p.precio_final}")
5. SQL Seguro con Parámetros (Punto 8)
Previene inyección SQL pasando variables como parámetros separados.

Python

print("\n--- RAW CON PARÁMETROS ---")
limite = 60
# El %s es el marcador de posición seguro
for p in Producto.objects.raw('SELECT * FROM productos_producto WHERE precio < %s', [limite]):
    print(f"{p.nombre}: ${p.precio}")
6. Escritura Directa con Cursor (Punto 9)
Para actualizaciones masivas o DELETE donde no necesitamos objetos.

Python

print("\n--- UPDATE DIRECTO ---")
with connection.cursor() as cursor:
    # Sube el precio $1 a todos los productos
    cursor.execute("UPDATE productos_producto SET precio = precio + 1")
    print(f"Filas afectadas: {cursor.rowcount}")
7. Lectura Directa con Cursor (Punto 10)
Recupera datos crudos (tuplas) sin la sobrecarga del ORM.

Python

print("\n--- SELECT CON CURSOR ---")
with connection.cursor() as cursor:
    cursor.execute("SELECT nombre, precio FROM productos_producto LIMIT 3")
    for fila in cursor.fetchall():
        print(f"Tupla: {fila}") # Salida: ('Laptop', Decimal('150.00'))
8. Procedimientos Almacenados (Punto 11)
Invoca lógica guardada en la base de datos (requiere haber creado el SP previamente).

Python

print("\n--- STORED PROCEDURE ---")
try:
    with connection.cursor() as cursor:
        cursor.callproc('sp_obtener_ofertas', [20]) # Busca productos < $20
        for fila in cursor.fetchall():
            print(f"Oferta: {fila[1]} a ${fila[2]}")
except Exception as e:
    print("El procedimiento no existe o falló:", e)


👤 Autor
Emily Quintana

Proyecto para el Módulo 7 - Actividad 5 (Bootcamp Python Fullstack)
