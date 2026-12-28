# Auditoría con triggers en MariaDB

Base de datos que registra sola cada cambio: quién lo hizo, cuándo, y qué valor había antes y después. Proyecto universitario en equipo para Bases de Datos II, de 2023.

```mermaid
flowchart LR
    A[Agregar, modificar o eliminar un registro] --> B[Trigger]
    B --> C[Tabla de auditoría]
    C --> D[Usuario, fecha, acción y valores]
```

Son 7 tablas, cada una con su tabla de auditoría y 3 triggers: 21 en total.

## Tablas

```mermaid
erDiagram
    Representante ||--o{ Empresa : representa
    Empresa ||--o{ Provedor : tiene
    Provedor ||--o{ Productos : surte
    Productos ||--o{ Ventas : "se vende en"
    Clientes ||--o{ Ventas : compra
    Factura ||--o{ Ventas : agrupa
```

## Qué guarda la auditoría

| Acción | Valor anterior | Valor nuevo |
|---|---|---|
| Agregado | | Sí |
| Modificado | Sí | Sí |
| Eliminado | Sí | |

Siempre guarda también el usuario, la fecha y hora, y el identificador del registro.

## Ejemplo

```sql
update Representante set Cargo = 'Gerente' where idRepresentante = 2;

select Usuario, Modificado, Accion, CargoAnt, CargoNew from Audi_Representante;
```

## Cómo usarlo

Todo está en `proyecto triggers.txt`. Copia y ejecuta cada sección por separado y en orden, porque los títulos y separadores del archivo no son SQL válido:

1. Usuarios y base de datos
2. Tablas y tablas de auditoría
3. Triggers
4. Datos de ejemplo, cambios y consultas

`ProyectoBDII.pdf` contiene las instrucciones de la materia.

## Nombres

- Tablas: empiezan con mayúscula, como `Empresa` o `Factura`.
- Auditoría: el prefijo `Audi_`, como `Audi_Empresa`.
- Triggers: la acción y la tabla, como `ActualizarEmpresa` o `EliminarVentas`. Para las altas se usa `Agregar` o `Insertar`.

## Límites

- Los usuarios de prueba no tienen contraseña y tienen todos los permisos. Úsalo solo en una base local.
- Si se elimina una empresa, sus proveedores y productos se borran en cascada, pero esos borrados no quedan en la auditoría: en las versiones de MariaDB de 2023, los cambios hechos por llaves foráneas no activan los triggers. Las versiones más recientes podrían comportarse distinto.
- Los datos de ejemplo son inventados.
