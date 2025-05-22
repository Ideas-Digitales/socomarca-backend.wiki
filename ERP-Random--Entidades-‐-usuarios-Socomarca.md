La siguiente tabla describe los campos del objeto **Entidad**: 
esto se obtiene a traves del enpoint 
```http://seguimiento.random.cl:3003/web32/entidades?rten=77666333-5``` <br> 
```http://seguimiento.random.cl:3003/web32/entidades (todas las entidades) ```

| Campo        | Descripción                            | Tipo            | Ejemplo                          |
|--------------|----------------------------------------|-----------------|----------------------------------|
| `IDMAEEN`    | Identificador interno de la entidad    | Integer         | 3665                             |
| `TIEN`       | Tipo de entidad                        | String          | `"C"` (Cliente)                  |
| `RTEN`       | RUT con dígito verificador             | String          | `"77666333-5"`                   |
| `KOEN`       | RUT sin dígito verificador             | String          | `"77666333"`                     |
| `SUEN`       | Código de sucursal                     | String          | `""`                             |
| `TIPOSUC`    | Tipo de sucursal                       | String          | `"P"` (Principal)                |
| `NOKOEN`     | Nombre legal de la entidad             | String          | `"EMPRESA 1"`                    |
| `FECREEN`    | Fecha de creación (ISO 8601, UTC)      | Date/String     | `"2025-05-20T17:01:57.720Z"`     |
| `SIEN`       | Nombre comercial de la entidad         | String          | `"EMPRESA UNO"`                  |
| `GIEN`       | Giro o actividad principal             | String          | `"PARTICULAR"`                   |
| `PAEN`       | Código de país                         | String          | `"CHL"`                          |
| `CIEN`       | Código de región                       | String          | `"13"`                           |
| `CMEN`       | Código de comuna                       | String          | `"13114"`                        |
| `DIEN`       | Dirección completa                     | String          | `"AV. VIC.MACKENNA 101, piso 7"` |
| `EMAIL`      | Correo electrónico principal           | String          | `"last@empresa1.cl"`             |
| `EMAILCOMER` | Correo electrónico comercial (opcional)| String          | `"second@empresa1.cl"`           |

para obtener campos especificos :
```
http://seguimiento.random.cl:3003/web32/entidades?rten=77666333-5&fields=IDMAEEN,TIEN,RTEN,SUEN,TIPOSUC,NOKOEN,FECREEN,SIEN,GIEN,PAEN,CIEN,CMEN,DTEN,UREN,DIEN

```
<br>
Consulta de region, comuna. ter1 CL (pais). ter2=13 numero region, ter3= comuna

http://seguimiento.random.cl:3003/territorios?ter1=CL&ter2=13&ter3=13114

** Mapeo users Socomarca**
| API (entidad)      | Tabla users             | Descripción                                 |
|--------------------|-------------------------|---------------------------------------------|
| `IDMAEEN`          | *(no guardar)*          | Solo para control interno, opcional         |
| `NOKOEN`           | `name`                  | Nombre legal de la entidad                  |
| `EMAIL`            | `email`                 | Correo electrónico principal                |
| `KOEN`             | `rut`                   | RUT sin dígito verificador (único)          |
| `SIEN`             | `business_name`         | Nombre comercial                            |

### Mapeo Address

| API (entidad) | addresses           | Notas                                 |
|---------------|---------------------|---------------------------------------|
| `DIEN`        | `address_line1`     | Dirección principal                   |
| `CMEN`        | `municipality_id`   | Buscar en tabla `municipalities`      |
| `DIEN`        | `phone`             | Telefono                              |
| `NOKOEN`      | `contact_name`      | Nombre                                |


