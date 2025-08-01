## Administradores (superadmin, admin)
read-admins [superadmin]  
create-admins [superadmin]  
update-admins [superadmin]  
delete-admins [superadmin]

## Usuarios (supervisor, editor, customer)
read-users [superadmin, admin]  
create-users [superadmin, admin]  
update-users [superadmin, admin]  
delete-users [superadmin, admin]

## Direcciones
read-all-addresses [superadmin, admin]  
read-own-addresses [superadmin, admin, customer]  
store-addresses [superadmin, admin, customer]  
update-addresses [superadmin, admin, customer]  
delete-addresses [superadmin, admin, customer]  

## Clientes
read-customers [supervisor]

## Perfil del propio usuario
read-own-profile [superadmin, admin, supervisor, editor, customer]  
update-profile [superadmin, admin, supervisor, editor]  
update-own-password [superadmin, admin, supervisor, editor, customer]

## Favoritos
read-own-favorites [customer]  
create-favorites [customer]  
delete-favorites [customer]

## Listas de favoritos
read-own-favorites-list [customer]  
create-favorites-list [customer]  
update-favorites-list [customer]  
delete-favorites-list [customer]

## Carro de compra
read-own-cart  [customer]  
delete-cart [customer]  
create-cart-items [customer]  
delete-cart-items [customer]

## Órdenes de compra
read-own-orders [customer]  
create-orders [customer]  
update-orders [customer]

## Marcas
read-all-brands [superadmin, admin, supervisor, editor, customer]

## Categorías
read-all-categories [superadmin, admin, supervisor, editor, customer]

## Subcategorías
read-all-subcategories [superadmin, admin, supervisor, editor, customer]

## FAQ
read-all-faqs [superadmin, admin, supervisor, editor, customer]  
create-faqs [superadmin, admin, editor]  
update-faqs [superadmin, admin, editor]  
delete-faqs [superadmin, admin, editor]

## Reportes
read-all-reports

## Precios
read-all-prices [superadmin, admin, supervisor, editor, customer]

## Productos
read-all-products [superadmin, admin, supervisor, editor, customer]

## Edición de contenido
read-content-settings [superadmin, admin, editor]  
update-content-settings [superadmin, admin, editor]

## Configuración del sistema
read-all-system-config [superadmin, admin]  
update-system-config [superadmin, admin]

## Municipalidades
update-municipalities

## Regiones
read-all-regions [superadmin, admin, supervisor, editor, customer]  
update-regions [superadmin, admin]

## Permisos
~read-all-permissions~

## Roles
read-all-roles [superadmin]  
read-user-roles [superadmin, admin]

## Métodos de pago
read-all-payment-methods [superadmin, admin]  
update-payment-methods [superadmin, admin]
