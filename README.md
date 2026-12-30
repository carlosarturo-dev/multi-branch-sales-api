# Multi-Branch Sales API

API REST para registrar ventas en distintas sucursales, mantener el inventario al día y consultar cuánto factura cada una.

El foco del proyecto está en la consistencia de los datos. Registrar una venta descuenta existencias y cancelarla las devuelve; si algo falla a medio camino, la operación se revierte por completo.

## Tecnologías

- Java 17 y Spring Boot 4
- Spring Data JPA, con Specifications para los filtros
- Bean Validation
- Oracle Database
- OpenAPI / Swagger UI
- Lombok y Maven

## Cómo funciona una venta

1. Se comprueba que existan la sucursal y cada producto.
2. Se valida que haya existencias suficientes.
3. Se descuenta el inventario y se guarda el precio vigente. El precio lo define el servidor, nunca el cliente.
4. Todo se confirma en una sola transacción.

Una venta cancelada no se borra: cambia de estado, devuelve los productos al inventario y queda disponible en el histórico. No puede cancelarse dos veces.

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/productos` | Lista productos, con filtros opcionales |
| `GET` `PUT` `DELETE` | `/api/productos/{id}` | Consulta, actualiza o elimina un producto |
| `POST` | `/api/productos` | Registra un producto |
| `GET` `POST` | `/api/sucursales` | Lista o registra sucursales |
| `GET` `PUT` `DELETE` | `/api/sucursales/{id}` | Consulta, actualiza o elimina una sucursal |
| `GET` `POST` | `/api/ventas` | Lista las ventas activas o registra una nueva |
| `GET` | `/api/ventas/{id}` | Consulta una venta activa |
| `PATCH` | `/api/ventas/{id}/cancelar` | Cancela una venta y repone el inventario |
| `GET` | `/api/ventas/canceladas` | Histórico de ventas canceladas |
| `GET` | `/api/reportes/ventas-por-sucursal` | Total facturado y productos vendidos por sucursal |

Los productos se pueden filtrar por `nombre`, `categoria`, `precioMin` y `precioMax`:

```http
GET /api/productos?categoria=Electronica&precioMin=100&precioMax=2000
```

Ejemplo para registrar una venta:

```http
POST /api/ventas
Content-Type: application/json

{
  "idSucursal": 1,
  "productos": [
    { "idProducto": 1, "cantidadProducto": 2 },
    { "idProducto": 2, "cantidadProducto": 1 }
  ]
}
```

## Cómo ejecutarlo

Necesitas JDK 17 o superior y una base de datos Oracle.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/carlosarturo-dev/multi-branch-sales-api.git
   cd multi-branch-sales-api
   ```

2. Define las variables de entorno:

   ```bash
   export PORT=8080
   export DB_URL=jdbc:oracle:thin:@//localhost:1521/FREEPDB1
   export DB_USER=tu_usuario
   export DB_PASS=tu_contraseña
   ```

3. La aplicación valida el esquema al iniciar, pero no lo crea. Si tu base de datos está vacía, en un entorno local puedes dejar que Hibernate genere las tablas:

   ```bash
   export SPRING_JPA_HIBERNATE_DDL_AUTO=update
   ```

4. Inicia la aplicación:

   ```bash
   ./mvnw spring-boot:run
   ```

Si no hay productos ni sucursales, se cargan algunos de ejemplo para que puedas probarla de inmediato. La documentación interactiva queda disponible en `http://localhost:8080/swagger-ui.html`.

## Estructura

```text
src/main/java/com/carlos/almacen
├── controllers      Endpoints REST
├── services         Reglas de negocio
├── repositories     Acceso a datos y consultas de reportes
├── specifications   Filtros dinámicos de productos
├── entities         Modelo de dominio
├── dto              Datos de entrada y salida
├── mappers          Conversión entre entidades y DTO
└── exceptions       Manejo global de errores
```

## Próximos pasos

- [ ] Incluir el script SQL del esquema
- [ ] Agregar pruebas del registro y la cancelación de ventas
- [ ] Manejar ventas simultáneas del mismo producto

## Autor

**Carlos Arturo Romero** · [@carlosarturo-dev](https://github.com/carlosarturo-dev)
