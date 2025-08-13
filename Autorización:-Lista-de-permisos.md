## Permisos sobre usuarios
create-users [superadmin, admin]  
create-admin-users [superadmin]  
read-users [superadmin, admin]  
read-admin-users [superadmin]  
update-users [superadmin, admin]  
delete-users [superadmin, admin]  
_Los roles considerados administradores son: superadmin y admin_  
_Los  roles considerados usuarios normales son: supervisor, editor y customer_

## Perfil del propio usuario
read-own-profile [superadmin, admin, supervisor, editor, customer]  
update-profile [superadmin, admin, supervisor, editor]  
update-own-password [superadmin, admin, supervisor, editor, customer]

## Direcciones
read-all-addresses [superadmin, admin]  
read-own-addresses [superadmin, admin, customer]  
create-addresses [superadmin, admin, customer]  
update-addresses [superadmin, admin, customer]  
delete-addresses [superadmin, admin, customer]  

## Clientes
read-customers [supervisor]  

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
read-all-reports [superadmin, admin]

## Precios
read-all-prices [superadmin, admin, supervisor, editor, customer]

## Productos
read-all-products [superadmin, admin, supervisor, editor, customer]

## Edición de contenido
read-content-settings [superadmin, admin, editor, customer]  
update-content-settings [superadmin, admin, editor]

## Configuración del sistema
read-all-system-config [superadmin, admin]  
update-system-config [superadmin, admin]

## Municipalidades
update-municipalities [superadmin, admin]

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
