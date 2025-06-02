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
Aquí tienes el contenido formateado en **Markdown**:

---

# Panel de Administración - Revisión y Requerimientos

## [[Reporte de Ventas](https://socomarca-frontend.vercel.app/admin/total-de-ventas)](https://socomarca-frontend.vercel.app/admin/total-de-ventas)

* El campo `montos` tiene dos campos: `min` y `max`.
* El cliente se puede escribir y seleccionar.

  * ✅ **Requiere endpoint**: `UserController` no permite buscar por nombre.
* El calendario cambia los datos del gráfico.

  * ✅ **Requiere endpoint**: Obtener datos del gráfico según filtros (`montos`, `cliente`, `rango de fecha`).
* El gráfico "Total de ingresos" no cambia con los filtros.

  * ✅ **Requiere endpoint**: Obtener datos del gráfico de total de ingresos (montos de venta).

---

## [[Transacciones Exitosas](https://socomarca-frontend.vercel.app/admin/transacciones-exitosas)](https://socomarca-frontend.vercel.app/admin/transacciones-exitosas)

* El campo `montos` tiene dos campos: `min` y `max`.
* El cliente se puede escribir y seleccionar.

  * ✅ **Requiere endpoint**: `UserController` no permite buscar por nombre.
* El calendario cambia los datos del gráfico.

  * ✅ **Requiere endpoint**: Obtener datos del gráfico según filtros (`montos`, `cliente`, `rango de fecha`).
* La tabla se ordena por fecha de creación.
* Las acciones son "Ver pedidos", que redirigen al detalle de la transacción.

  * ✅ **Requiere endpoint**: Obtener los pedidos de la transacción exitosa.

---

## [[Cliente que más compra (Figma)](https://socomarca-frontend.vercel.app/admin/cliente-mas-compra)](https://socomarca-frontend.vercel.app/admin/cliente-mas-compra)

* ❌ Página no disponible (Error 404).

---

## [[Productos con más ventas](https://socomarca-frontend.vercel.app/admin/productos-mas-ventas)](https://socomarca-frontend.vercel.app/admin/productos-mas-ventas)

* Filtro por cliente + categoría (categoría más comprada por el cliente).

  * ✅ **Requiere endpoint**: Buscar cliente (`UserController`).
  * ✅ **Requiere endpoint**: Obtener productos más vendidos.
* Cliente se puede escribir y seleccionar.
* La tabla se ordena por suma total del monto de venta, **no** por cantidad de productos vendidos.

---

## [[Comunas con más ventas](https://socomarca-frontend.vercel.app/admin/comunas-mas-ventas)](https://socomarca-frontend.vercel.app/admin/comunas-mas-ventas)

* Filtro por cliente + varias comunas (checkbox).
* Cliente se puede escribir y seleccionar.

  * ✅ **Requiere endpoint**: Obtener comunas con más ventas.
  * ✅ **Requiere endpoint**: Buscar clientes y seleccionar múltiples (`UserController`).
* La tabla se ordena por suma total del monto de venta, **no** por cantidad de productos vendidos.

  * ✅ **Requiere endpoint**: Obtener categorías más vendidas.

---

## [[Categorías con más ventas](https://socomarca-frontend.vercel.app/admin/categoria-mas-ventas)](https://socomarca-frontend.vercel.app/admin/categoria-mas-ventas)

* Filtro por cliente + categoría.

  * ✅ **Requiere endpoint**: Buscar cliente (`UserController`).
  * ✅ **Requiere endpoint**: Obtener categorías más vendidas.
* Cliente se puede escribir y seleccionar.
* La tabla se ordena por suma total del monto de venta, **no** por cantidad de productos vendidos.

---

## [[Transacciones Fallidas](https://socomarca-frontend.vercel.app/admin/transacciones-fallidas)](https://socomarca-frontend.vercel.app/admin/transacciones-fallidas)

* Campo `montos`: `min` y `max`.
* Cliente se puede escribir y seleccionar.
* El calendario cambia los datos del gráfico.
* Tabla ordenada por fecha de creación.
* Acciones: "Ver pedidos" (redirige a detalles).

---

## [[Productos](https://socomarca-frontend.vercel.app/admin/productos)](https://socomarca-frontend.vercel.app/admin/productos)

* Buscador por nombre o SKU.
* Filtros: categoría, proveedor, orden.
* Tabla ordenada por nombre del producto.

---

## [[Categorías](https://socomarca-frontend.vercel.app/admin/categorias)](https://socomarca-frontend.vercel.app/admin/categorias)

* Lista de categorías.
* Búsqueda por nombre.
* Se puede ordenar por...

---

## [[Clientes](https://socomarca-frontend.vercel.app/admin/clientes)](https://socomarca-frontend.vercel.app/admin/clientes)

* Lista de clientes.
* Búsqueda por nombre.
* Se puede ordenar por...

---

## [[Información del Sitio](https://socomarca-frontend.vercel.app/admin/informacion-sitio)](https://socomarca-frontend.vercel.app/admin/informacion-sitio)

* Edita datos del sitio.
* Incluir **repetidor** para redes sociales.

---

## [[Términos y Condiciones / Política de Privacidad](https://socomarca-frontend.vercel.app/admin/politicas-privacidad)](https://socomarca-frontend.vercel.app/admin/politicas-privacidad) / [[Link](https://socomarca-frontend.vercel.app/admin/terminos-condiciones)](https://socomarca-frontend.vercel.app/admin/terminos-condiciones)

* Editor **WYSIWYG**.

---

## [[Preguntas Frecuentes](https://socomarca-frontend.vercel.app/admin/preguntas-frecuentes)](https://socomarca-frontend.vercel.app/admin/preguntas-frecuentes)

* Se puede activar/desactivar la página.
* Editor **WYSIWYG** con repetidor.

---

## [[Mensaje de Cliente (Slider Home)](https://socomarca-frontend.vercel.app/admin/mensaje-cliente)](https://socomarca-frontend.vercel.app/admin/mensaje-cliente)

* Subida de 2 fotos y un mensaje.
* Las dimensiones de las imágenes son **recomendaciones**, no requeridas.

---

## [[Listar Usuarios](https://socomarca-frontend.vercel.app/users)](https://socomarca-frontend.vercel.app/users)

* Tabla con usuarios.
* Búsqueda por nombre o email.
* Acciones:

  * **Editar** (modal tipo Lightbox, permite cambiar contraseña).
  * **Eliminar**.
* Cambio de rol disponible.

---

## [[Crear Usuario](https://socomarca-frontend.vercel.app/create-user)](https://socomarca-frontend.vercel.app/create-user)

* Crear usuario con:

  * Cambio de rol.
  * Cambio de contraseña.
* Roles están predefinidos.
* Permisos de roles pendientes (**Laravel Policy**).





