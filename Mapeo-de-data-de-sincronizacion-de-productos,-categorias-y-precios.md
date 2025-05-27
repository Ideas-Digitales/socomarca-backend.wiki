# Mapeo de Categorias: API Random → Base de Datos Local

[/app/Jobs/SyncRandomCategories.php]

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


# Mapeo de Productos: API Random → Base de Datos Local

## 1. Mapeo de Campos
| Campo API | Campo BD | Tipo | Descripción |
|-----------|----------|------|-------------|
| `KOPR` | `sku` | string | Código único del producto |
| `NOKOPR` | `name` | string | Nombre del producto |
| `FMPR` | `category_id` | foreign key | Código de categoría principal |
| `PFPR` | `subcategory_id` | foreign key | Código de subcategoría |


# Mapeo de Datos: API Random → Base de Datos Local (Precios)

## 1. Mapeo de Campos
| Campo API | Campo BD | Tipo | Descripción |
|-----------|----------|------|-------------|
| `kopr` | `product_id` | string | ID del producto |
| `nombre` (lista) | `price_list_id` | string | ID de la lista de precios |
| `nombre` (unidad) | `unit` | string | Unidad de medida |
| `prunneto[0]['f']` | `price` | decimal | Precio neto |

## 2. Proceso de Sincronización
- Método: `updateOrCreate`
- Claves únicas compuestas:
  - `product_id`
  - `price_list_id`
  - `unit`

- Proceso:
  1. Itera sobre listas de precios
  2. Para cada lista, itera sobre unidades
  3. Crea/actualiza precio para cada combinación



