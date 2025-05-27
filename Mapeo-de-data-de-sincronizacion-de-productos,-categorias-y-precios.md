# Mapeo de Datos: API Random → Base de Datos Local

[/home/javier/id/socomarca-backend/app/Jobs/SyncRandomCategories.php]

## 1. Mapeo de Campos
| Campo API | Campo BD | Tipo |
|-----------|----------|------|
| `CODIGO` | `code` | string |
| `NOMBRE` | `name` | string |
| `NIVEL` | `level` | integer |
| `LLAVE` | `key` | string |

Se almacenan los datos de la API únicamente para poder hacer la sincronización, createOrUpdate(). No son necesarias para el sitio como tal

## 2. Estructura de Niveles
### Nivel 1
- Se almacena en tabla `categories`
- Representa categorías principales

### Nivel 2
- Se almacena en tabla `subcategories`
- Tiene referencia a `category_id`
- Padre: Nivel 1

### Nivel 3
- Se almacena en tabla `subcategories`
- Tiene referencia a `category_id`
- Padre: Nivel 1
