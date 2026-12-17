# Entrega 4 - Interfaz Gráfica (GUI)
## Sistema de Gestión de Estacionamiento UTN FRLP (Grupo 07 — Proyecto Final)

Este documento acompaña a los mockups y al diagrama de flujo de navegación de las pantallas correspondientes a los dos requerimientos modelados en las entregas anteriores: Alta de un Acceso de ingreso (RF-015 / RF-017) y Alta de un Registro de invitado (RF-018). Explica qué muestra y qué pide cada pantalla, a qué validación del modelo de sistemas corresponde cada mensaje y qué decisiones se tomaron donde las historias de usuario no definen el comportamiento.

---

## 1. Pantallas

En el diagrama de flujo, **M** indica una pantalla principal, **PU** un popup (ventana emergente modal) y **R** un popup con retorno a la pantalla desde la que se abrió.

### 1.1 Main (M)

Pantalla de inicio de la garita, con dos opciones: **Alta acceso** y **Alta invitado**.

### 1.2 Alta acceso (M)

| Campo | Tipo | Detalle |
|---|---|---|
| Estacionamiento | Solo lectura, autocompletado | El del puesto de control (ver 3.1) |
| Patente `*` | Ingreso del operador | Se digita de forma manual (HU-015.2). Al ingresarla se busca el vehículo |
| Nombre, Apellido | Solo lectura, autocompletado | Del conductor asociado a la patente |
| Tipo de vehículo, Marca, Modelo, Color | Solo lectura, autocompletado | Del vehículo encontrado |
| Cupo restante | Informativo | Cupos libres del tipo del vehículo en el estacionamiento |
| Tarifa | Informativo | Tarifa vigente, o "Ya abonado hoy" si la cuenta ya tiene un débito del día |

Botones: **Cancelar** y **Continuar** (equivale al "Confirmar Ingreso" de HU-032.3).

### 1.3 Alta invitado (M)

| Campo | Tipo | Detalle |
|---|---|---|
| Estacionamiento | Solo lectura, autocompletado | El del puesto de control |
| Patente `*` | Ingreso del operador | HU-018.1 |
| Tipo de vehículo `*` | Ingreso del operador (Auto o Moto) | Necesario para controlar el cupo por tipo. Si la patente es de un invitado anterior, se autocompleta en solo lectura (ver 3.7) |
| Nombre `*`, Apellido `*` | Ingreso del operador | HU-018.1. Nunca se autocompletan |
| Detalle de la visita `*` | Ingreso del operador | Detalle o motivo, HU-018.1 |
| Cupo restante | Informativo | Del tipo de vehículo elegido |
| Tarifa a cobrar | Informativo | Para que el operador cobre en el acto (ver 3.4) |

Botones: **Cancelar** y **Continuar**.

### 1.4 Popups (PU)

| Popup | Cuándo se muestra | Qué permite |
|---|---|---|
| Fuera de horario | Al abrir cualquiera de las dos altas con el estacionamiento cerrado, por horario o por cierre manual | Solo aceptar |
| Sin cupo | No hay cupo disponible para el tipo de vehículo | Solo aceptar |
| No registrado | La patente buscada en Alta acceso no existe. Muestra: "Vehículo no registrado. Utilice la opción Alta invitado. Si el conductor es un usuario registrado, solicite el alta del vehículo al personal autorizado" (ver 3.10) | Solo aceptar |
| Patente registrada | La patente ingresada en Alta invitado ya pertenece a un conductor registrado. Indica registrar el acceso normal y agrega: "Si el vehículo cambió de dueño, solicite la baja del vehículo al personal autorizado" (ver 3.7) | Solo aceptar |
| Restricción leve (R) | El vehículo tiene una restricción de nivel leve. Muestra el detalle | Cancelar o aceptar y continuar |
| Restricción crítica | El vehículo tiene una restricción crítica. Muestra el detalle | Solo aceptar. El ingreso queda bloqueado |
| Restricción de usuario | El conductor no está habilitado (estado Deshabilitado o Bloqueado). Muestra el estado | Solo aceptar. El ingreso queda bloqueado |
| Vehículo denegado | Cualquier otro motivo de rechazo del vehículo (ya figura dentro, dado de baja). Muestra el motivo | Solo aceptar |
| Acceso confirmado | El acceso se registró correctamente | Aceptar. Para un conductor con débito ofrece ver el comprobante digital (HU-017.4) |

---

## 2. Flujo de navegación

- **Main:** lleva a Alta acceso, Alta invitado o, si el estacionamiento está cerrado, a Fuera de horario.
- **Alta acceso:** puede llevar a No registrado, Restricción leve (con retorno a la pantalla), Restricción crítica, Restricción de usuario, Vehículo denegado, Sin cupo o Acceso confirmado.
- **Alta invitado:** puede llevar a Patente registrada, Sin cupo o Acceso confirmado. Cuando el vehículo pertenece a un invitado que vuelve, también puede llevar a Restricción leve, Restricción crítica o Vehículo denegado.

Todos los popups de rechazo vuelven a la pantalla desde la que se abrieron.

---

## 3. Aclaraciones y decisiones

### 3.1 El estacionamiento se autocompleta

HU-015.1 indica que el operador selecciona el estacionamiento de destino antes de digitar la patente. En el diseño, cada puesto de control (computadora) tiene un estacionamiento asignado, por lo que el campo se completa automáticamente y se muestra en solo lectura. El requisito se cumple de forma automática: el sistema siempre sabe a qué estacionamiento corresponde el ingreso. El modelo de sistemas no cambia, porque los controladores reciben el estacionamiento como parámetro. La asignación se guarda como configuración del puesto, fuera del dominio, ya que `Usuario` no se relaciona con `Estacionamiento`.

### 3.2 El vehículo se consulta antes de confirmar

Al digitar la patente, el sistema evalúa el vehículo de inmediato (HU-032.1) y muestra sus datos y las advertencias antes de confirmar (HU-032.2). Por eso el controlador de la entrega de GRASP recibe el `Vehiculo` como objeto y no una patente: la búsqueda ocurre en la interfaz, antes de llegar al sistema.

### 3.3 Qué ingresa el operador y qué completa el sistema

- **En Alta acceso, el operador solo digita la patente.** Los datos del vehículo y del conductor se muestran en solo lectura.
- **En Alta invitado, ingresa todos los datos del formulario**, porque el invitado no existe previamente en el sistema.
- **En ambas, el sistema completa solo** la fecha y hora de ingreso, el estado "Dentro" y el operador que registra el ingreso, tomado de la sesión.

### 3.4 Tarifa y cobro

- **Alta acceso:** el débito de la tarifa es automático y se realiza una sola vez por día, sin importar el estacionamiento (HU-015.5 y HU-017). Por eso, si el conductor ya pagó ese día, la pantalla muestra "Ya abonado hoy" y el ingreso se permite igual.
- **Alta invitado:** no genera débito (HU-018.3). La tarifa se muestra como "Tarifa a cobrar" porque se asume que el cobro se realiza de forma presencial, en el acto y en efectivo, fuera del sistema (supuesto planteado en la entrega de GRASP). Es un dato informativo, no un cobro del sistema.

### 3.5 Cupo por tipo de vehículo

Cada estacionamiento tiene cupos separados para autos y motos. Por eso el "Cupo restante" se calcula para el tipo del vehículo: en Alta acceso, el tipo del vehículo encontrado, y en Alta invitado, el tipo elegido en el formulario. El popup Sin cupo lo aclara: "no tiene cupo disponible para ese tipo de vehículo".

### 3.6 Tipo de vehículo en el alta de invitado

HU-018.1 solo pide nombre, apellido, patente y detalle. Se agrega el tipo de vehículo porque sin él no se puede calcular el cupo del estacionamiento.

### 3.7 Invitado que vuelve y vehículo que cambió de dueño

Un invitado puede ingresar varias veces sin convertirse en conductor registrado. Si la patente ya pertenece a un vehículo invitado de una visita anterior, el vehículo se reutiliza y lo único que se registra es la persona invitada: cada visita genera un nuevo registro de invitado y un nuevo acceso. Por eso un mismo vehículo puede tener visitas de distintas personas, por ejemplo si el vehículo de un invitado pasó a otra persona.

**Qué se autocompleta y qué no:**
- **Datos del vehículo:** al ingresar una patente ya registrada como invitada, se completa el tipo de vehículo y se muestra en solo lectura, porque pertenece al vehículo y no a la persona.
- **Datos de la persona:** nombre, apellido y detalle de la visita **nunca se autocompletan**. El operador los ingresa en cada visita, ya que el invitado puede ser otra persona.

**Si la patente pertenece a un conductor registrado**, se muestra el popup Patente registrada (RN-003) y el operador debe usar Alta acceso. Si el vehículo fue vendido o cedido a otra persona, el conductor registrado debe dar de baja el vehículo: la baja sirve para desvincular un rodado que el conductor "ya no utiliza o no posee", y la patente queda liberada para asociarse a otro conductor o registrarse como invitada (HU-007.2). Por eso el popup indica solicitar la baja al personal autorizado.

**Límite del diseño:** si una persona ajena a la comunidad compra el vehículo de un conductor registrado y entra antes de que se dé de baja, el sistema lo trata como el vehículo del conductor y no permite registrarlo como invitado. Los requerimientos no definen este caso, y se resuelve con la baja del vehículo.

La interfaz solo ofrece Alta invitado para patentes no registradas o ya registradas como invitadas.

### 3.8 Qué bloquea y qué solo advierte

- **Advierte y permite continuar:** una restricción leve (HU-032.2). El operador puede cancelar o aceptar.
- **Bloquea el ingreso:** una restricción crítica (HU-032.3), un conductor no habilitado, un vehículo que ya figura dentro o dado de baja, el estacionamiento cerrado y la falta de cupo.

### 3.9 Fuera del alcance de estas pantallas

- El registro de egreso (RF-016) no forma parte de los casos de uso modelados.
- El estado de sincronización del acceso (HU-033.1) y el registro temporal offline con sincronización posterior (RF-029) no se contemplan en estas pantallas.

### 3.10 Persona que aparece con un vehículo nuevo

Si en Alta acceso la patente no existe en el sistema, se muestra el popup No registrado, que indica utilizar Alta invitado. Esto se apoya en la respuesta de Grupo 07: cualquier vehículo que ingrese sin un conductor registrado asociado se procesa como invitado, incluidos los miembros de la comunidad que no tengan su cuenta. Una persona con un vehículo nuevo es, para el sistema, un invitado hasta que el personal autorizado asocie el vehículo a su cuenta (HU-005).

Hasta ese momento, el ingreso no genera débito y el cobro se realiza de forma presencial y en efectivo, como con cualquier invitado (ver 3.4). Si el conductor es un usuario registrado, el popup indica solicitar el alta del vehículo al personal autorizado.

---

## 4. Fuentes utilizadas

- Plan de Gestión del Alcance — Estacionamiento UTN (Grupo 07)
- Documento de Historias de Usuario (HU-005, HU-007, HU-013, HU-015, HU-017, HU-018, HU-032, HU-035)
- Reglas de negocio RN-002 y RN-003
- Respuestas de Grupo 07 sobre el tratamiento de vehículos sin conductor registrado
- Modelo de sistemas (Entrega 2) y modelo de persistencia (Entrega 3)