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