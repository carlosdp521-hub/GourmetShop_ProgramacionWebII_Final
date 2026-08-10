# GourmetShop — Programación Web II

Aplicación full stack académica para una tienda online de alimentos y productos gourmet.

## Requerimientos cubiertos
- Registro de usuarios.
- Inicio de sesión y control de sesiones PHP.
- Catálogo de vinos, quesos y chocolates.
- Agregar productos al carrito.
- Modificar cantidades.
- Eliminar/vaciar productos del carrito.
- Confirmación de pedidos.
- Base de datos MySQL `GOURMET`.
- Formularios PHP y consultas preparadas PDO.
- Validaciones JavaScript/HTML5.
- Bootstrap para navegación, botones y formularios.
- Contraseñas almacenadas con `password_hash`.
- Transacción para confirmar pedidos y actualizar inventario.
- Estructura preparada para Git/GitHub.

## Instalación en XAMPP
1. Copiar la carpeta `GourmetShop` a `C:\xampp\htdocs\`.
2. Iniciar Apache y MySQL.
3. Abrir phpMyAdmin.
4. Importar `database.sql`.
5. Revisar `config/database.php`.
6. Abrir `http://localhost/GourmetShop/index.php`.

## Crear administrador
Por seguridad, el proyecto no incluye una contraseña de administrador en texto plano. Registra un usuario normal y luego, desde phpMyAdmin, ejecuta:
`UPDATE USUARIOS SET rol='admin' WHERE email='tu_correo@ejemplo.cl';`

## GitHub
```bash
git init
git add .
git commit -m "Proyecto final Programacion Web II"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/gourmetshop.git
git push -u origin main
```

## Evidencias recomendadas
- Inicio y navegación.
- Registro.
- Validación de contraseña.
- Inicio de sesión.
- Catálogo.
- Agregar/modificar/eliminar carrito.
- Confirmación del pedido.
- Mis pedidos.
- Administración de productos.
- phpMyAdmin con tablas.
- Repositorio GitHub con archivos en `main`.
