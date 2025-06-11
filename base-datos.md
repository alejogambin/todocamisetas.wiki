# Esquema de Base de Datos - Todo Camisetas

A continuación se describe la estructura de la base de datos utilizada por el proyecto **Todo Camisetas**.

---

## Tablas

### 1. Tabla `camiseta`

Almacena la información de cada camiseta disponible en el sistema.

| Columna               | Tipo           | Restricciones                   | Descripción                        |
|-----------------------|----------------|----------------------------------|------------------------------------|
| id                    | BIGINT UNSIGNED| PRIMARY KEY, AUTO_INCREMENT      | Identificador único                |
| titulobigint          | VARCHAR(255)   | NOT NULL                        | Título descriptivo                 |
| club                  | VARCHAR(255)   | NOT NULL                        | Club al que pertenece              |
| pais                  | VARCHAR(255)   | NOT NULL                        | País de origen                     |
| tipo                  | VARCHAR(255)   | NOT NULL                        | Tipo de camiseta                   |
| color                 | VARCHAR(255)   | NOT NULL                        | Color principal                    |
| precio                | BIGINT         | NOT NULL                        | Precio base                        |
| tallas disponibles    | CHAR(255)      | NOT NULL                        | Tallas disponibles                 |
| detalles              | VARCHAR(255)   | NOT NULL                        | Detalles adicionales               |
| codigo de producto    | VARCHAR(255)   | NOT NULL                        | SKU único                          |

---

### 2. Tabla `cliente`

Almacena los datos de los clientes B2B.

| Columna               | Tipo           | Restricciones                   | Descripción                        |
|-----------------------|----------------|----------------------------------|------------------------------------|
| id                    | BIGINT UNSIGNED| PRIMARY KEY, AUTO_INCREMENT      | Identificador único                |
| nombre                | BIGINT         | NOT NULL                        | Nombre comercial                   |
| rut                   | BIGINT         | NOT NULL                        | RUT o ID comercial                 |
| direccion             | BIGINT         | NOT NULL                        | Dirección                          |
| categoria             | BIGINT         | NOT NULL                        | Categoría (Regular/Preferencial)   |
| contacto              | BIGINT         | NOT NULL                        | Contacto (nombre/correo)           |
| porcentaje de oferta  | BIGINT         |                                 | Porcentaje de descuento            |

---

### 3. Tabla `preciodeoferta`

Almacena los precios de oferta personalizados para cada cliente y camiseta.

| Columna      | Tipo            | Restricciones                   | Descripción                        |
|--------------|-----------------|----------------------------------|------------------------------------|
| id           | BIGINT UNSIGNED | PRIMARY KEY, AUTO_INCREMENT      | Identificador único                |
| id_camiseta  | BIGINT UNSIGNED | NOT NULL, FOREIGN KEY            | Referencia a la camiseta           |
| id_cliente   | BIGINT UNSIGNED | NOT NULL, FOREIGN KEY            | Referencia al cliente              |
| precio       | BIGINT          | NOT NULL                         | Precio de oferta calculado         |

---

## Restricciones y Relaciones

- **UNIQUE**:  
  - `preciodeoferta_id_camiseta_unique` en `id_camiseta`  
  - `preciodeoferta_id_cliente_unique` en `id_cliente`

- **FOREIGN KEY**:  
  - `preciodeoferta_id_cliente_foreign` (`id_cliente`) referencia a `cliente(id)`
  - `preciodeoferta_id_camiseta_foreign` (`id_camiseta`) referencia a `camiseta(id)`

---

## Notas

- Las restricciones UNIQUE en `preciodeoferta` sobre `id_camiseta` y `id_cliente` impiden que un cliente o camiseta tengan más de un precio de oferta asociado.
- Los campos con espacios deben ser referenciados entre comillas invertidas (\`) en consultas SQL.
- Los tipos de datos BIGINT para campos como `nombre`, `direccion`, etc., pueden ser ajustados a VARCHAR si se requiere almacenar texto.

---
diseño de base de datos 
![image](https://github.com/user-attachments/assets/acf8cb08-ed45-451f-81bd-5768c501a590)
