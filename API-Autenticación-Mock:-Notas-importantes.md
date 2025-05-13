# Dummy data

**200 POST /api/auth/token**
* rut: *cualquiera*
* password: "strongPassword"

**401 POST /api/auth/token**
* rut: *cualquiera*
* password: "wrong-password"

**200 POST /api/auth/restore/code**
* rut: *cualquiera excepto 111111111**

**422 POST /api/auth/restore/code (RUT inválido no encontrado en la base de datos)**
* rut: 111111111

**200 PUT /api/auth/restore/password**
* verification_code: 007007567
* password: New$trongPassw0rd
* password_confirmation: New$trongPassw0rd

**422 PUT /api/auth/restore/password (código inválido)**
* verification_code: *cualquiera distinto de 007007567*
* password: New$trongPassw0rd
* password_confirmation: New$trongPassw0rd

**422 PUT /api/auth/restore/password (confirmación de contraseña inválida)**
* verification_code: 007007567
* password: Newstrongpassword
* password_confirmation: New$trongPassw0rd

**422 PUT /api/auth/restore/password (todos los campos inválidos)**
* verification_code: *cualquiera distinto de 007007567*
* password: *cualquiera distinto de New$trongPassw0rd*
* password_confirmation: *cualquiera distinto de New$trongPassw0rd*

# Addresses / Endpoints

**401 GET /api/addresses**
* header Authorization: *distinto de eNdortIemARicAlTARMERaCTranthirO*

**200 GET /api/addresses**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*

**401 POST /api/addresses**
* header Authorization: *distinto de eNdortIemARicAlTARMERaCTranthirO*

**422 POST /api/addresses (todos los campos inválidos)**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*
* address_line1: *null*
* address_line2: *null*
* postal_code: *null*
* is_default: *null*
* type: *null*
* phone: *null*
* contact_name: *null*
* user_id: *null*
* municipality_id: *null*

**201 POST /api/addresses**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*
* address_line1: *Address Street #321*
* address_line2: *Small House*
* postal_code: *25700000*
* is_default: *true*
* type: *shipping*
* phone: *998877665*
* contact_name: *Contact*
* user_id: *1*
* municipality_id: *1*

**401 GET /api/addresses/:id**
* header Authorization: *distinto de eNdortIemARicAlTARMERaCTranthirO*

**422 GET /api/addresses/:id**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*
* id: *distinto de un entero*

**200 GET /api/addresses/:id**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*

**401 PUT /api/addresses/:id**
* header Authorization: *distinto de eNdortIemARicAlTARMERaCTranthirO*

**422 PUT /api/addresses/:id**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*
* id: *distinto de un entero*

**422 PUT /api/addresses/:id (todos los campos inválidos)**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*
* address_line1: *null*
* address_line2: *null*
* postal_code: *null*
* is_default: *null*
* type: *null*
* phone: *null*
* contact_name: *null*
* user_id: *null*
* municipality_id: *null*

**200 PUT /api/addresses/:id**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*
* address_line1: *Address Street #321*
* address_line2: *Small House*
* postal_code: *25700000*
* is_default: *true*
* type: *shipping*
* phone: *998877665*
* contact_name: *Contact*
* user_id: *1*
* municipality_id: *1*

**401 DELETE /api/addresses/:id**
* header Authorization: *distinto de eNdortIemARicAlTARMERaCTranthirO*

**422 DELETE /api/addresses/:id**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*
* id: *distinto de un entero*

**200 DELETE /api/addresses/:id**
* header Authorization: *eNdortIemARicAlTARMERaCTranthirO*