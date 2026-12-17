# Entrega 3 - Modelo de Persistencia
## Sistema de Gestión de Estacionamiento UTN FRLP (Grupo 07 — Proyecto Final)

Este documento acompaña al diagrama entidad-relación de la base de datos (`DSI_1.pdf`, generado en dbdiagram.io) y explica cómo se obtuvo a partir del modelo de dominio y del modelo de sistemas de las entregas anteriores: qué tabla corresponde a cada clase, cómo se resolvió cada asociación y qué decisiones de mapeo se tomaron.

---

## 1. Del modelo de dominio al modelo de datos

El modelo de dominio no incluye identificadores (decisión de la cátedra en la Entrega 1: un id subrogado es un patrón de mapeo objeto-relacional, no un concepto del negocio). Esta entrega es justamente donde aparece ese mapeo, por lo que las reglas aplicadas son:

- **Una tabla por clase del dominio.** Las 14 clases del dominio (`Usuario`, `Cuenta`, `Vehiculo`, `Acceso`, `Estacionamiento`, `Transaccion`, `Tarifa`, `Promocion`, `Anulacion`, `Restriccion`, `RegistroInvitado`, `RegistroAsistencia`, `Notificacion` y `Auditoria`) tienen su tabla, con los mismos atributos.
- **Clave primaria `ido`** en todas las tablas: entero autoincremental. Es la clave subrogada que el dominio no tenía.
- **Claves foráneas:** cada asociación se resuelve con una columna `idX` que referencia la clave primaria de la otra tabla.
- **Sin enumerados en la base.** La base de datos no aplica tipos enumerados: los atributos que en el dominio son enumerados se guardan como `varchar` y el sistema controla los valores permitidos (siete columnas, ver sección 4).
- **Lo que no se persiste:** las operaciones (`estaDentro()`, `validarIngreso()`, etc.), los constructores, getters y setters, los controladores y las clases `...DB` del modelo de sistemas. Tampoco los valores derivados, ver 3.5.

---

## 2. Tablas

| Tabla | Columnas |
|---|---|
| `Usuario` | `ido`, `nombre` varchar(50), `apellido` varchar(50), `email` varchar(100), `passwordHash` varchar(200), `estado` varchar(20), `dni` int, `rol` varchar(30) |
| `Cuenta` | `ido`, `saldoActual` decimal(12,2), `idUsuario` |
| `Vehiculo` | `ido`, `patente` varchar(10), `marca` varchar(20), `modelo` varchar(20), `color` varchar(20), `tipo` varchar(10), `activo` boolean, `idConductor`, `idRestriccion` |
| `Restriccion` | `ido`, `nivel` varchar(10), `motivo` varchar(50), `fechaHora` datetime, `idUsuario` |
| `Estacionamiento` | `ido`, `capacidadAutos` int, `capacidadMotos` int, `horaApertura` time, `horaCierre` time, `nombre` varchar(50), `cerradoManual` boolean |
| `Acceso` | `ido`, `fechaHoraIngreso` datetime, `fechaHoraEgreso` datetime, `estado` varchar(20), `idUsuarioIngreso`, `idUsuarioEgreso`, `idRegistroInvitado`, `idVehiculo`, `idEstacionamiento` |
| `RegistroInvitado` | `ido`, `nombre` varchar(50), `apellido` varchar(50), `detalle` varchar(100), `idVehiculo` |
| `Transaccion` | `ido`, `fechaHora` datetime, `monto` decimal(10,2), `tipo` varchar(10), `estado` varchar(10), `montoExtra` decimal(10,2), `idCuenta`, `idPromocion`, `idTarifa`, `idAcceso` |
| `Anulacion` | `ido`, `fecha` date, `motivo` varchar(100), `idUsuario`, `idTransaccion` |
| `Tarifa` | `ido`, `monto` decimal(10,2), `vigenciaDesde` datetime, `vigenciaHasta` datetime |
| `Promocion` | `ido`, `porcentaje` decimal(5,2), `vigenciaDesde` datetime, `vigenciaHasta` datetime, `activa` boolean, `montoMinimo` decimal(10,2) |
| `Notificacion` | `ido`, `mensaje` varchar(500), `fechaHoraEnvio` datetime, `tipo` varchar(10), `idEmisor`, `idDestinatario` |
| `RegistroAsistencia` | `ido`, `fecha` date, `horaIngreso` time, `horaEgreso` time, `idEmpleado` |
| `Auditoria` | `ido`, `fechaHora` datetime, `accion` varchar(50), `detalle` varchar(100), `ipCliente` varchar(30), `idUsuario` |

Los importes (`saldoActual`, `monto`, `montoExtra`, `montoMinimo`) son `decimal` y no `float`, para evitar errores de redondeo en operaciones con dinero.

Las columnas `estado`, `tipo` y `nivel` son de texto (`varchar`) porque la base no usa enumerados. Sus valores permitidos están en la sección 4.

---

## 3. Asociaciones y decisiones de mapeo

### 3.1 Relaciones y multiplicidades

La columna "Multiplicidad" corresponde a la asociación del modelo de dominio. En las asociaciones uno a muchos la clave foránea está en la tabla del lado "muchos". En las uno a uno, la clave foránea tiene restricción de unicidad (`unique`).

| Clave foránea | Referencia | Obligatoria | Multiplicidad |
|---|---|---|---|
| `Cuenta.idUsuario` | `Usuario` | Sí, única | `Usuario 1 — 0..1 Cuenta` |
| `Vehiculo.idConductor` | `Usuario` | No | `Usuario 0..1 — 0..* Vehiculo` |
| `Vehiculo.idRestriccion` | `Restriccion` | No, única | `Vehiculo 0..1 — 0..1 Restriccion` |
| `Restriccion.idUsuario` | `Usuario` | Sí | `Usuario 1 — 0..* Restriccion` |
| `Acceso.idVehiculo` | `Vehiculo` | Sí | `Vehiculo 1 — 0..* Acceso` |
| `Acceso.idEstacionamiento` | `Estacionamiento` | Sí | `Estacionamiento 1 — 0..* Acceso` |
| `Acceso.idUsuarioIngreso` | `Usuario` | Sí | `Usuario 1 — 0..* Acceso` (rol `Registro Ingreso`) |
| `Acceso.idUsuarioEgreso` | `Usuario` | No | `Usuario 0..1 — 0..* Acceso` (rol `Registro Egreso`) |
| `Acceso.idRegistroInvitado` | `RegistroInvitado` | No, única | `Acceso 0..1 — 0..1 RegistroInvitado` |
| `RegistroInvitado.idVehiculo` | `Vehiculo` | Sí | `Vehiculo 1 — 0..* RegistroInvitado` |
| `Transaccion.idCuenta` | `Cuenta` | Sí | `Cuenta 1 — 0..* Transaccion` |
| `Transaccion.idTarifa` | `Tarifa` | No | `Tarifa 0..1 — 0..* Transaccion` |
| `Transaccion.idPromocion` | `Promocion` | No | `Promocion 0..1 — 0..* Transaccion` |
| `Transaccion.idAcceso` | `Acceso` | No, única | `Acceso 0..1 — 0..1 Transaccion` |
| `Anulacion.idTransaccion` | `Transaccion` | Sí, única | `Transaccion 1 — 0..1 Anulacion` |
| `Anulacion.idUsuario` | `Usuario` | Sí | `Usuario 1 — 0..* Anulacion` |
| `Notificacion.idDestinatario` | `Usuario` | Sí | `Usuario 1 — 0..* Notificacion` (rol `Destinatario`) |
| `Notificacion.idEmisor` | `Usuario` | No | `Usuario 0..1 — 0..* Notificacion` (rol `Emisor`) |
| `RegistroAsistencia.idEmpleado` | `Usuario` | Sí | `Usuario 1 — 0..* RegistroAsistencia` (rol `Empleado`) |
| `Auditoria.idUsuario` | `Usuario` | Sí | `Usuario 1 — 0..* Auditoria` |

### 3.2 Dónde va la clave foránea en las asociaciones uno a uno

En las asociaciones `0..1 — 0..1` la clave foránea puede ir de cualquier lado, así que se la ubicó en la tabla que referencia a la otra:

- `Transaccion.idAcceso`: el débito se crea al registrar el acceso y se vincula a él. Un acceso tiene a lo sumo una transacción y una transacción a lo sumo un acceso (las cargas de saldo no tienen acceso).
- `Vehiculo.idRestriccion`: el vehículo apunta a su restricción vigente, y una restricción pertenece a un solo vehículo.
- `Acceso.idRegistroInvitado`: el acceso del invitado apunta al registro de esa visita. Como el registro de invitado se crea junto con su acceso en cada visita, la relación es uno a uno, y por eso la columna es única.

En `Cuenta.idUsuario` y `Anulacion.idTransaccion` la clave foránea es obligatoria además de única, porque la cuenta no puede existir sin su usuario ni la anulación sin su transacción.

### 3.3 Invitados

Un vehículo invitado es un `Vehiculo` con `idConductor` nulo (RN-002), sin cuenta ni débito asociado. Cada visita de un invitado genera un nuevo `RegistroInvitado` (con el nombre, apellido y detalle de la persona) y un nuevo `Acceso`. Por eso un mismo vehículo puede tener varios registros de invitado (`RegistroInvitado.idVehiculo` no es único), y cada acceso apunta como máximo a un registro.

### 3.4 Históricos y datos opcionales

- `Transaccion` guarda su propio `monto` y la referencia a la `Tarifa` aplicada, por lo que un cambio de tarifa no altera las transacciones pasadas.
- `Tarifa.vigenciaHasta` nulo indica la tarifa vigente actual.
- `Transaccion.montoExtra` solo se completa en las cargas de saldo con promoción (HU-014.5). En un débito queda sin valor.
- `Vehiculo.marca`, `modelo` y `color` pueden quedar vacíos: un vehículo invitado se registra solo con patente y tipo (HU-018.1).
- `Acceso.fechaHoraEgreso` y `idUsuarioEgreso` quedan vacíos mientras el vehículo está dentro. A las 23:59 los accesos abiertos pasan al estado `Cerrado automático` (HU-038).

### 3.5 Valores que no se almacenan

Se calculan a partir de los datos y no tienen columna, para evitar inconsistencias:

- **Cupos disponibles de un estacionamiento y tipo de vehículo:** capacidad (`capacidadAutos` o `capacidadMotos`) menos la cantidad de `Acceso` con `estado = Dentro` de ese `Estacionamiento` cuyo `Vehiculo` tiene ese `tipo`.
- **`Transaccion.montoFinal`:** `monto + montoExtra`, para las cargas.
- **Si un vehículo está dentro:** existencia de un `Acceso` suyo con estado `Dentro`.
- **Si ya se cobró hoy:** existencia de una `Transaccion` de tipo `Débito` y estado `Confirmada` en la cuenta con la fecha de hoy.

---

## 4. Valores permitidos de las columnas de texto

La base de datos no aplica enumerados. Los enumerados del dominio (`EstadoUsuario`, `TipoNotificacion`, `TipoTransaccion`, `EstadoTransaccion`, `EstadoAcceso`, `TipoVehiculo` y `NivelRestriccion`) se mantienen en el modelo de dominio y en el modelo de sistemas, y en la base cada uno pasa a ser una columna `varchar`. La longitud de cada columna alcanza para el valor más largo. Controlar que solo se guarden valores válidos es responsabilidad del sistema, que trabaja con el enumerado del dominio y guarda su valor como texto.

| Columna | Tipo | Valores permitidos |
|---|---|---|
| `Usuario.estado` | varchar(20) | Deshabilitado, Bloqueado, Activo |
| `Notificacion.tipo` | varchar(10) | Email, Interna |
| `Transaccion.tipo` | varchar(10) | Carga, Débito |
| `Transaccion.estado` | varchar(10) | Anulada, Confirmada |
| `Acceso.estado` | varchar(20) | Dentro, Fuera, Cerrado automático |
| `Vehiculo.tipo` | varchar(10) | Auto, Moto |
| `Restriccion.nivel` | varchar(10) | Leve, Crítica |

---

## 5. Relación con el modelo de sistemas

Las clases de persistencia de la entrega de GRASP son las que accederían a estas tablas:

| Clase | Operación | Tablas involucradas |
|---|---|---|
| `VehiculoDB` | `persistir(vehiculo)` | `Vehiculo` |
| `RegistroInvitadoDB` | `persistir(registro)` | `RegistroInvitado` |
| `AccesoDB` | `persistir(acceso)` | `Acceso` y, si hay débito, la `Transaccion` vinculada |
| `CuentaDB` | `actualizar(cuenta)` | `Cuenta` y su `Transaccion` nueva |
| `TarifaDB` | `obtenerVigente()` | `Tarifa`: la que cumple `vigenciaDesde <= ahora` y (`vigenciaHasta` nula o `>= ahora`) |

---

## 6. Fuentes utilizadas

- Plan de Gestión del Alcance — Estacionamiento UTN (Grupo 07)
- Matriz de Trazabilidad de Requerimientos (criterios de aceptación)
- Documento de Historias de Usuario (HU-001 a HU-038)
- Modelo de dominio (Entrega 1) y modelo de sistemas (Entrega 2)
- Entrevistas con Grupo 07, por mail