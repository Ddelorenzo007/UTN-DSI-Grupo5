# Actividad 2 - Modelado de Sistema
## Sistema de Gestión de Estacionamiento UTN FRLP (Grupo 07 — Proyecto Final)

Este documento acompaña al diagrama dede clases del modelo de sistemas y desarrolla los 2 requerimientos funcionales elegidos del proyecto: Alta de un Acceso de ingreso (RF-015 / RF-017) y Alta de un Registro de invitado (RF-018).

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

## 2. Decisiones de diseño y supuestos

### 2.1 Validaciones antes de crear nada

`Vehiculo.validarIngreso()` y `Estacionamiento.validarIngreso(tipo)` devuelven `null` si no hay problema y un mensaje si lo hay. El controlador corta el flujo cuando recibe un mensaje y avanza cuando recibe `null`. La restricción crítica se chequea primero (HU-032.3). Así, si una validación falla, no se crea ni se guarda nada.

### 2.2 Un flujo por evento de sistema

`RegistroAccesoController` y `RegistroInvitadoController` son flujos independientes: cada uno recibe su evento externo y no se llaman entre sí. Lo que comparten vive en las clases de dominio (`validarIngreso`, `Acceso.crear`), no en un controlador.

### 2.3 El vehículo llega como objeto

La consulta del vehículo por patente se hace antes de llegar al sistema, y el controlador recibe el `Vehiculo`. En el registro de invitado, si el vehículo no está registrado (`null`) se registra como invitado con `nuevoInvitado`, y si ya lo está se reutiliza sin hacer nada más con él.

Se asume que la interfaz solo ofrece la opción 'Registrar invitado' cuando la patente no está registrada o ya pertenece a un invitado; el vehículo de un conductor registrado ingresa por el flujo de ingreso normal, con débito."

### 2.4 Débito automático

La tarifa se cobra una sola vez por día, sin importar el estacionamiento (HU-015.5): si la cuenta ya tiene un débito confirmado ese día, el ingreso se permite pero no se cobra de nuevo (`Cuenta.tieneDebitoEn`). La `Cuenta` es la experta en modificar su saldo (`debitar`), que puede quedar negativo (RN-004).

### 2.5 Cobro a los invitados (supuesto)

El ingreso de un invitado no genera débito (HU-018.3) y su vehículo no tiene conductor ni cuenta. Se asume que el cobro se realiza de forma presencial, en el acto y en efectivo, fuera del sistema.

El operador que dio de alta el ingreso del invitado queda registrado en el `Acceso` (`registroIngreso`), que se asocia al `RegistroInvitado`.

### 2.6 El invitado ocupa cupo

El registro de invitado crea un `Acceso` asociado al estacionamiento, por lo que cuenta para los cupos del tipo de su vehículo. Para eso se agrega el tipo de vehículo (Auto o Moto) a los datos que se piden al registrar un invitado, ya que HU-018.1 no lo menciona.

---

## 3. Fuentes utilizadas

- Plan de Gestión del Alcance — Estacionamiento UTN (Grupo 07)
- Matriz de Trazabilidad de Requerimientos (criterios de aceptación)
- Documento de Historias de Usuario (HU-001 a HU-038)
- Entrevistas con Grupo 07, por mail
- Tercera corrección de la cátedra (Demian) sobre `Entrega1.3`
- Confirmaciones y correcciones posteriores de la cátedra sobre el alta de acceso y el registro de invitado