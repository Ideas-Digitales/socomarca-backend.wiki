# Requerimientos

## RFN200

### Descripción del requerimiento
El administrador del sitio debe ser capaz de actualizar la informacion de cualquier usuario

### Roles
* Administrador
* Cliente

*Si el requerimiento es un proceso en segundo plano puede no estar relacionado con ningún rol*

### Flujos de datos adicionales relacionados
Hay un proceso en segundo plano que sincroniza la información desde Random ERP

### Flujo que satisface el requerimiento
PUT /api/users/{userId}

*El "flujo" en cuestión puede ser una solcitud HTTP, un proceso en segundo plano o puede no estar desarrollado aún*

### Dudas adicionales
Ninguna


#Analisis de cosas pendientes

Reporte de ventas
https://socomarca-frontend.vercel.app/admin/total-de-ventas
El field montos, tiene 2 campos, min y max.
El cliente se puede escribir y seleccionar 
 - Se requiere agregar un endpoint, el UserController no tiene la posiblidad de buscar por nombre
El calendario cambia los datos el grafico. 
 - Endpoint para obtener los datos del grafico, se requiere agregar un endpoint segun los filtros (montos, cliente, rango de fecha)
Grafico "Total de ingresos" no cambia con los filtros.
 - Se requiere agregar un endpoint para el grafico de total de ingresos (Montos de venta)



Transacciones Exitosas
https://socomarca-frontend.vercel.app/admin/transacciones-exitosas
El field montos, tiene 2 campos, min y max.
El cliente se puede escribir y seleccionar
 - Se requiere agregar un endpoint, el UserController no tiene la posiblidad de buscar por nombre
El calendario cambia los datos el grafico. 
 - Endpoint para obtener los datos del grafico, se requiere agregar un endpoint segun los filtros (montos, cliente, rango de fecha)
La tabla viene ordenada por fecha de creacion.
Las acciones todas son "ver pedidos", que llevaran a otra pagina para ver el detalle
 - Se requiere agregar un endpoint para obtener los pedidos de la transaccion exitosa


Cliente que mas compra (Figma)
https://socomarca-frontend.vercel.app/admin/cliente-mas-compra
404


Productos con más ventas
https://socomarca-frontend.vercel.app/admin/productos-mas-ventas
Se puede filtar por cliente + categoria (Que categoria compro mas el cliente)
 - Se requiere agregar un endpoint, el UserController no tiene la posiblidad de buscar por nombre
 - Se requiere agregar un endpoint para obtener los productos mas vendidos
El cliente se puede escribir y seleccionar (Consulta al backend)
La tabla se ordena por la suma total del monto de venta, no por la cantidad de productos vendidos.


Comunas con más ventas
https://socomarca-frontend.vercel.app/admin/comunas-mas-ventas
Se puede filtar por cliente + varias comunas (checkbox)
El cliente se puede escribir y seleccionar (Consulta al backend)
- Se requiere agregar un endpoint para obtener las comunas mas vendidas
- Se requiere agregar un endpoint, el UserController no tiene la posiblidad de buscar por nombre y seleccionar varios 
La tabla se ordena por la suma total del monto de venta, no por la cantidad de productos vendidos.
- Se requiere agregar un endpoint para obtener las categorias mas vendidas
 

Categorías con más ventas
https://socomarca-frontend.vercel.app/admin/categoria-mas-ventas
Se puede filtar por cliente + categoria (Que categoria compro mas el cliente)
 - Se requiere agregar un endpoint, el UserController no tiene la posiblidad de buscar por nombre
El cliente se puede escribir y seleccionar (Consulta al backend)
La tabla se ordena por la suma total del monto de venta, no por la cantidad de productos vendidos.
- Se requiere agregar un endpoint para obtener las categorias mas vendidas


https://socomarca-frontend.vercel.app/admin/transacciones-fallidas
El field montos, tiene 2 campos, min y max.
El cliente se puede escribir y seleccionar (Consulta al backend)
El calendario cambia los datos el grafico. 
La tabla viene ordenada por fecha de creacion.
Las acciones todas son "ver pedidos", que llevaran a otra pagina para ver el detalle


https://socomarca-frontend.vercel.app/admin/productos
Buscador de productos por nombre, sku
Filtros de categoria, por proveedor y orden
La tabla se ordena por nombre del producto.

Categorias
https://socomarca-frontend.vercel.app/admin/categorias
Solo lista las categorias y las busca por nombre
Tambien se puede ordenar por...


Clientes
https://socomarca-frontend.vercel.app/admin/clientes
Solo lista los clientes y los busca por nombre
Tambien se puede ordenar por...

Informacion del sitio
https://socomarca-frontend.vercel.app/admin/informacion-sitio
Edita datos del sitio
Incluir repetidor para las redessociales

Terminos y condiciones / Politica de privacidad
https://socomarca-frontend.vercel.app/admin/politicas-privacidad / https://socomarca-frontend.vercel.app/admin/terminos-condiciones
Editor WYSIWYG

Preguntas frecuentes
https://socomarca-frontend.vercel.app/admin/preguntas-frecuentes 
Se puede desactivar/activar la pagina
Editor WYSIWYG con Repetidor

Mensaje de cliente (Slider Home)
https://socomarca-frontend.vercel.app/admin/mensaje-cliente
Sube 2 fotos y un mensaje.
Las dimensiones de las son son "RECOMENDACIONES", no son requeridas


Listar usuario
https://socomarca-frontend.vercel.app/users
Tabla con lista de usuarios
Se puede buscar por nombre o email
Acciones de "Editar" y "Eliminar"
Editar es un Lightbox (se puede cambiar la contraseña directamente)
Se puede cambiar el rol del usuario


https://socomarca-frontend.vercel.app/create-user
Crear usuario
Se puede cambiar el rol del usuario
Se puede cambiar la contraseña del usuario
Los roles estan predefinidos, no se puede crear.
Los permisos de los roles estan pendientes. (Crear con Laravel Policy)










