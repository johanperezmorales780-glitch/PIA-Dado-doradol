# Proyecto Integrador de Aprendizaje (PIA) — Base de Datos II

## 1. Nombre del negocio y nombre de la base de datos

* **Nombre del negocio:** Ludoteca de Mesa *El Dado Dorado*
* **Nombre de la base de datos:** `DadoDoradoDB`

## 2. Historia de usuario

Como administrador de *El Dado Dorado*, quiero registrar clientes y juegos de mesa, controlar sus bajas lógicas sin perder historial, actualizar precios con respaldo automático en un histórico, registrar cada renta de juego conservando el precio cobrado al momento y consultar reportes de rentas, ingresos y nivel de cliente para operar el negocio sin errores ni borrados destructivos.

## 3. Descripción del negocio

*El Dado Dorado* es una ludoteca local especializada en la renta de juegos de mesa. Cada cliente se clasifica en un perfil de membresía que únicamente sirve para agruparlo (no modifica los precios ni los totales a pagar). El negocio ofrece un catálogo de juegos de mesa con precio de renta vigente y atiende a clientes que pueden permanecer activos o ser dados de baja sin borrarse del sistema. Cada vez que cambia el precio de un juego, el sistema conserva automáticamente un registro del cambio en un histórico, mientras que las rentas anteriores mantienen intacto el precio con el que se cobraron en su momento.

## 4. El hecho principal del negocio

* **Nombre del hecho:** **Renta**
* **Qué sucede cada vez:** Un cliente activo renta un juego de mesa activo por una cantidad de unidades rentadas (entre 1 y 10).
* **Qué se debe guardar de ese hecho:** El cliente que rentó, el juego de mesa rentado, la fecha y hora de la renta, la cantidad de unidades rentadas y el precio unitario cobrado en ese momento (copiado del precio vigente del juego al registrar la renta).
* **Sobre el total de la renta:** El total de cada renta es el resultado de multiplicar la cantidad de unidades rentadas por el precio unitario cobrado en ese momento. **Este total no se guarda en la tabla de rentas**; se calcula dinámicamente en las vistas y funciones cuando se consulta la información.

## 5. Lo que el negocio ya tiene definido

Todos los datos iniciales de las dos tablas siguientes arrancan activos.

* **Catálogo con 4 datos exactos (Perfiles de membresía):**

| Membresia |
| :--- |
| Casual |
| Explorador |
| Estratega |
| Coleccionista |

* **Producto/servicio principal con 6 datos exactos (Juegos de mesa):**

| Nombre | Tema | DuracionMinutos | PrecioRenta |
| :--- | :--- | :---: | :---: |
| Códice Arcano | Estrategia | 90 | 120.00 |
| Ruta de los Faros | Familiar | 45 | 85.00 |
| Noche de Susurros | Fiesta | 30 | 70.00 |
| Último Bastión | Cooperativo | 120 | 150.00 |
| Mercaderes del Desierto | Estrategia | 180 | 190.00 |
| Duelo de Dados | Fiesta | 20 | 55.00 |

## 6. Flujo de negocio paso a paso con un cliente imaginario

1. **Sofía Mendoza** (`sofia.mendoza@ejemplo.mx`) llega por primera vez a *El Dado Dorado* y se registra con la membresía **Explorador**.
2. El encargado revisa el catálogo de juegos y elige **Códice Arcano** (tema Estrategia, 90 minutos, precio vigente $120.00).
3. Sofía realiza una **Renta** de 2 unidades de **Códice Arcano**; el sistema guarda el precio unitario cobrado de $120.00. Al consultar esa renta, el total calculado es de $240.00.
4. Semanas después, el negocio sube el precio de **Códice Arcano** a $150.00 mediante el procedimiento de actualización; el trigger guarda automáticamente el cambio en el histórico de precios.
5. Sofía vuelve a realizar una **Renta** de 1 unidad de **Códice Arcano**: esa nueva renta guarda el precio unitario cobrado de $150.00 (total calculado de $150.00), mientras que su renta anterior conserva el precio unitario cobrado de $120.00 (total calculado de $240.00).
6. Si Sofía decide no volver, se le da de baja lógica (`Activo = 0`), conservando todo su historial de rentas.

## 7. Reglas de negocio claras

* Cada cliente tiene un **correo único**.
* Cada cliente pertenece a **un solo elemento del catálogo** (una sola membresía).
* La membresía solo sirve para clasificar al cliente; **no aplica descuentos ni altera precios ni totales**.
* Los **nombres son únicos** tanto en el catálogo de membresías como en los juegos de mesa.
* El **precio** del juego de mesa debe ser **mayor a cero**.
* En cada renta, la **cantidad de unidades rentadas** tiene un rango mínimo de **1** y máximo de **10**.
* Clientes, membresías y juegos de mesa se dan de baja con **`Activo`** (baja lógica); **no se borran**.
* Cada renta **copia el precio unitario cobrado en ese momento** (no depende de futuros cambios de precio).
* El total de la renta (`Cantidad * PrecioCobrado`) **no se almacena**; se calcula en vistas y funciones.

## 8. Histórico de precios

* Arranca **vacío**.
* Guarda qué juego de mesa cambió, precio anterior, precio nuevo y fecha/hora.
* Nadie escribe a mano: lo llena un **trigger** (`inserted` / `deleted`).
* Si un `UPDATE` no cambia el precio (precio anterior igual al precio nuevo), **no se registra nada**.

## 9. Datos iniciales que debes inventar

* Mínimo **10 clientes** y **20 rentas**.
* Clientes distribuidos entre las **4 membresías**.
* **2 clientes** que nunca hayan realizado ninguna renta.
* **2 juegos de mesa** nunca rentados.
* Al menos **1 cliente dado de baja** (`Activo = 0`).
* Restricciones de datos iniciales: **no usar** `prueba1@correo.com`, `prueba2@correo.com` **ni fechas de diciembre de 2026**.

## 10. Lista de 11 objetos programados

01 `usp_insertarCliente`
02 `usp_darDeBajaCliente`
03 `usp_insertarJuegoMesa`
04 `usp_actualizarPrecioJuegoMesa`
05 `usp_registrarRenta`
06 `usp_obtenerRentasPorFecha`
07 `ufn_totalCobradoJuegoMesa`
08 `ufn_nivelCliente`
09 `vw_DetalleRenta`
10 `vw_ResumenJuegoMesa`
11 `trg_registrarHistoricoPrecio`<img width="959" height="472" alt="image" src="https://github.com/user-attachments/assets/51983a23-7bd7-457d-a92f-10bb4078cf0e" />
