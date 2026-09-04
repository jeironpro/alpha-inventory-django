# alpha-inventory-django

Sistema web de gestión de inventario desarrollado con Django y MySQL: administra artículos, suplidores, clientes y marcas, y gestiona las compras y ventas del negocio con cuentas de usuario independientes.

## Características

- Cuentas de usuario con registro y activación por correo (enlace con token), inicio y cierre de sesión y recuperación de contraseña.
- Artículos con código, descripción, talla, marca, referencia, ubicación, costo, precio, ITBIS, cantidad, unidad de medida y margen de beneficio.
- Registro, listado, edición y eliminación de suplidores, clientes y marcas.
- Compras y ventas asociadas a encargados de compras y de ventas.
- Consulta y control de movimientos del inventario por usuario.
- Panel de administración de Django para la gestión avanzada de los datos.
- Separación de las vistas de gestión en plantillas propias del sitio.

## Tecnologías

- Python 3 con Django (proyecto configurado para Django 4.2+).
- Base de datos MySQL (configurada en `settings.py`).
- HTML5, CSS3 y JavaScript con plantillas Django (Jinja).

## Instalación y uso

1. Clona el repositorio y crea un entorno virtual:

   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: .\venv\Scripts\activate
   ```

2. Instala Django y el driver de MySQL:

   ```bash
   pip install django mysqlclient
   ```

3. Crea la base de datos `alphainventory` en MySQL e importa el esquema (`alpha_inventory.sql`).

4. Revisa la conexión a la base de datos en `AlphaInventoryDjangoBD/settings.py` (host, usuario y contraseña) y aplica las migraciones:

   ```bash
   python manage.py migrate
   ```

5. Inicia el servidor de desarrollo:

   ```bash
   python manage.py runserver
   ```

   Y abre la dirección que muestra Django (por defecto `http://127.0.0.1:8000`).

## Estructura del proyecto

```
alpha-inventory-django/
├── manage.py
├── AlphaInventoryDjangoBD/    # proyecto Django (settings, urls)
├── AlphaInventory/            # aplicación principal
│   ├── models.py              # modelos del sistema
│   ├── views.py               # lógica de las vistas
│   ├── admin.py
│   ├── forms.py
│   ├── urls.py
│   ├── migrations/
│   ├── templates/
│   └── static/
├── alpha_inventory.sql        # esquema de la base de datos
├── ManualDeUso.pdf            # manual del usuario
└── alpha-inventory.pdf        # documentación del sistema
```

## Licencia
Este proyecto está bajo la licencia **MIT**.  
Consulta el archivo [LICENSE](LICENSE) para más detalles.
