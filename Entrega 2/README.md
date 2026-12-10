# Actividad 2 - Modelado de Sistema
## Sistema de Gestión de Estacionamiento UTN FRLP (Grupo 07 — Proyecto Final)

Este documento acompaña al diagrama de clases del modelo de sistemas y desarrolla los 2 requerimientos funcionales elegidos del proyecto: Alta de un Acceso de ingreso (RF-015 / RF-017) y Alta de un Registro de invitado (RF-018).

---

## 1. Correcciones aplicadas de la entrega 1

### 1.1 Los vehículos se diferencian por tipo

**Observación de la cátedra:** los vehículos pueden ser de 2 tipos (auto o moto) y los cupos del estacionamiento se diferencian por tipo.

**Corrección:** `Vehiculo` tiene ahora el atributo `tipo` (Auto o Moto). `Estacionamiento` reemplaza `capacidadMaxima` por `capacidadAutos` y `capacidadMotos`, y los cupos se calculan en base al tipo de vehículo: `cuposDisponibles(tipo)`. Las bicicletas quedan fuera del modelo: entran por otra puerta y tienen estacionamiento y control propios.

### 1.2 Usuario sin vehículo

**Observación de la cátedra:** un usuario podría no tener vehículo.

**Corrección:** la asociación queda `Usuario "0..1" → "0..*" Vehiculo`. Del lado de `Vehiculo` la multiplicidad es `0..*` (un usuario puede no tener ninguno o tener varios) y del lado de `Usuario` es `0..1` (un vehículo puede no tener conductor, como ocurre con los invitados).

### 1.3 Clase Tarifa

Se agregó la clase `Tarifa` (`monto`, `vigenciaDesde`, `vigenciaHasta` opcional), asociada a `Transaccion "0..*" → "0..1" Tarifa`. Hace referencia al monto fijo que debe cobrarse al momento de dar de alta un acceso (HU-015.5). La `Transaccion` guarda su propio `monto`, por lo que un cambio de tarifa no altera las transacciones históricas.

### 1.4 `montoExtra` se mantiene en Transacción

**Confirmación de la cátedra:** es correcto guardar el monto extra en la transacción. Es un atributo opcional, porque solo aplica a las cargas de saldo con promoción (HU-014.5); un débito por ingreso no tiene bonificación.

---

## 2. Correcciones aplicadas de la devolución de la entrega 2

### 2.1 `nuevoInvitado` y los datos del vehículo

**Observación de la cátedra:** en `nuevoInvitado()` deberían registrarse todos los datos del vehículo.

**Justificación:** `nuevoInvitado(patente, tipo)` recibe la patente y el tipo, que son los únicos datos del vehículo que solicita HU-018.1 (el tipo se agregó para controlar los cupos) y los únicos obligatorios en el modelo. `marca`, `modelo` y `color` son opcionales y se completan recién cuando el vehículo se asocia formalmente a un conductor (HU-005). Es decir, la operación registra todos los datos del vehículo que el requerimiento pide y que el modelo exige.

### 2.2 Un solo condicional para cobrar y para registrar el vehículo

**Observación de la cátedra:** los condicionales `if (cobra)` e `if (esNuevo)` del final de los controladores repetían los que ya existían más arriba.

**Corrección:**

- En `registrarIngreso`, `CuentaDB.actualizar(cuenta)` pasa dentro del bloque que genera el débito. Con eso desaparece la variable `cobra` y la condición se evalúa una sola vez.
- En `registrarInvitado`, `VehiculoDB.persistir(vehiculo)` pasa dentro del `if (vehiculo == null)` donde se crea el vehículo invitado.

Una consecuencia de lo segundo es que un vehículo nuevo se guarda antes de validar el ingreso: si el ingreso se rechaza (estacionamiento cerrado o sin cupo), el vehículo igualmente queda registrado como invitado. Es coherente con la regla del registro: si el vehículo no está registrado se registra, y si ya lo está no se hace nada.

### 2.3 Constructores, getters y setters

**Observación de la cátedra:** agregar constructores, getters y setters a las clases vinculadas a los casos de uso.

**Corrección:** se agregaron a `Vehiculo`, `Acceso`, `RegistroInvitado`, `Transaccion`, `Cuenta`, `Tarifa`, `Estacionamiento`, `Usuario` y `Restriccion`:

- Cada clase tiene un constructor con los datos con los que se inicializa. Las operaciones de creación (`nuevoInvitado`, `Acceso.crear`, `RegistroInvitado.crear`, `Transaccion.crearDebito`) delegan en el constructor.
- Cada atributo tiene su `getX()` y su `setX(x)`, y cada asociación su operación de navegación (`Conductor()`, `Cuenta()`, `Acceso()`, etc.) y su setter o `agregarX`.
- Los setters del lado "muchos" de una asociación también agregan el objeto a la colección del otro extremo. Por ejemplo, `Acceso.setVehiculo(vehiculo)` llama a `vehiculo.agregarAcceso(self)`, de modo que el acceso queda registrado tanto en el vehículo como en el estacionamiento y se cuenta para los cupos.

### 2.4 Getters y setters

Para no ocupar tanto espacio en el diagrama, los getters y setters no se dibujaron en las clases. Quedan escritos en esta sección y siguen siendo parte del diseño.

**Convención:**

- Cada atributo tiene un `getX()` y un `setX(x)` que leen y asignan su valor. Por ejemplo, `Vehiculo.getPatente()` devuelve `self.patente` y `Vehiculo.setPatente(patente)` asigna `self.patente = patente`.
- Cada asociación tiene una operación de navegación con el nombre de la clase destino o su rol (por ejemplo, `Vehiculo.Conductor()`) y una operación para establecerla: un `setX` si el extremo es `0..1` o `1`, o un `agregarX` si es `0..*`.
- Los setters del lado "muchos" de una asociación también agregan el objeto a la colección del otro extremo. Por ejemplo, `Acceso.setVehiculo(vehiculo)` ejecuta `vehiculo.agregarAcceso(self)`.

| Clase | Getters y setters de atributos | Operaciones de asociación |
|---|---|---|
| `Vehiculo` | `patente`, `tipo`, `marca`, `modelo`, `color`, `activo` | `Conductor()` / `setConductor`, `Restriccion()` / `setRestriccion`, `Acceso()` / `agregarAcceso`, `RegistroInvitado()` / `agregarRegistroInvitado` |
| `Acceso` | `fechaHoraIngreso`, `fechaHoraEgreso`, `estado` | `Vehiculo()` / `setVehiculo`, `Estacionamiento()` / `setEstacionamiento`, `RegistroIngreso()` / `setRegistroIngreso`, `RegistroEgreso()` / `setRegistroEgreso`, `Transaccion()` / `setTransaccion`, `RegistroInvitado()` / `setRegistroInvitado` |
| `RegistroInvitado` | `apellido`, `nombre`, `detalle` | `Vehiculo()` / `setVehiculo` |
| `Transaccion` | `fechaHora`, `monto`, `tipo`, `estado`, `montoExtra` | `Cuenta()` / `setCuenta`, `Tarifa()` / `setTarifa` |
| `Cuenta` | `saldoActual` | `Usuario()` / `setUsuario`, `Transaccion()` / `agregarTransaccion` |
| `Tarifa` | `monto`, `vigenciaDesde`, `vigenciaHasta` | — |
| `Estacionamiento` | `nombre`, `capacidadAutos`, `capacidadMotos`, `horaApertura`, `horaCierre`, `cerradoManual` | `Acceso()` / `agregarAcceso` |
| `Usuario` | `nombre`, `apellido`, `email`, `passwordHash`, `dni`, `rol`, `estado` | `Cuenta()` / `setCuenta`, `Vehiculo()` / `agregarVehiculo` |
| `Restriccion` | `nivel`, `motivo`, `fechaHora` | `Usuario()` / `setUsuario` |

---

## 3. Decisiones de diseño y supuestos

### 3.1 Validaciones antes de crear nada

`Vehiculo.validarIngreso()` y `Estacionamiento.validarIngreso(tipo)` devuelven `null` si no hay problema y un mensaje si lo hay. El controlador corta el flujo cuando recibe un mensaje y avanza cuando recibe `null`. La restricción crítica se chequea primero (HU-032.3). Así, si una validación falla, no se crea ni se guarda nada del acceso.

### 3.2 Un flujo por evento de sistema

`RegistroAccesoController` y `RegistroInvitadoController` son flujos independientes: cada uno recibe su evento externo y no se llaman entre sí. Lo que comparten vive en las clases de dominio (`validarIngreso`, `Acceso.crear`), no en un controlador.

### 3.3 El vehículo llega como objeto

La consulta del vehículo por patente se hace antes de llegar al sistema, y el controlador recibe el `Vehiculo`. En el registro de invitado, si el vehículo no está registrado (`null`) se registra como invitado con `nuevoInvitado`, y si ya lo está se reutiliza sin hacer nada más con él.

Se asume que la interfaz solo ofrece la opción 'Registrar invitado' cuando la patente no está registrada o ya pertenece a un invitado; el vehículo de un conductor registrado ingresa por el flujo de ingreso normal, con débito.

### 3.4 Débito automático

La tarifa se cobra una sola vez por día, sin importar el estacionamiento (HU-015.5): si la cuenta ya tiene un débito confirmado ese día, el ingreso se permite pero no se cobra de nuevo (`Cuenta.tieneDebitoEn`). La `Cuenta` es la experta en modificar su saldo (`debitar`), que puede quedar negativo (RN-004).

### 3.5 Cobro a los invitados (supuesto)

El ingreso de un invitado no genera débito (HU-018.3) y su vehículo no tiene conductor ni cuenta. Se asume que el cobro se realiza de forma presencial, en el acto y en efectivo, fuera del sistema.

El operador que dio de alta el ingreso del invitado queda registrado en el `Acceso` (`registroIngreso`), que se asocia al `RegistroInvitado`.

### 3.6 El invitado ocupa cupo

El registro de invitado crea un `Acceso` asociado al estacionamiento, por lo que cuenta para los cupos del tipo de su vehículo. Para eso se agrega el tipo de vehículo (Auto o Moto) a los datos que se piden al registrar un invitado, ya que HU-018.1 no lo menciona.

### 3.7 Restricciones no críticas

Solo la restricción crítica bloquea el ingreso (HU-032.3). El aviso de las restricciones no críticas lo muestra la interfaz al consultar el vehículo antes de confirmar el ingreso, por lo que los controladores no lo devuelven.

### 3.8 Persistencia

La persistencia no se modela. Las clases `VehiculoDB`, `AccesoDB`, `CuentaDB`, `TarifaDB` y `RegistroInvitadoDB` existen para que el dominio no dependa de ella y concentran las búsquedas y los guardados.

---

## 4. Fuentes utilizadas

- Plan de Gestión del Alcance — Estacionamiento UTN (Grupo 07)
- Matriz de Trazabilidad de Requerimientos (criterios de aceptación)
- Documento de Historias de Usuario (HU-001 a HU-038)
- Entrevistas con Grupo 07, por mail
- Tercera corrección de la cátedra (Demian) sobre `Entrega1.3`
- Confirmaciones y correcciones posteriores de la cátedra sobre el alta de acceso y el registro de invitado
- Devolución de la cátedra sobre la entrega de GRASP