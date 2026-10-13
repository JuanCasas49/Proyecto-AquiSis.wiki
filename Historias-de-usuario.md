
Formato utilizado: **Como** [rol], **quiero** [funcionalidad], **para** [beneficio].
Cada historia incluye criterios de aceptación y estimación en puntos de historia (escala Fibonacci: 1, 2, 3, 5, 8).

---

### HU-01 — Registro de usuario
**Como** visitante, **quiero** registrarme con mi correo electrónico y contraseña, **para** poder acceder a las funcionalidades del sistema.

**Criterios de aceptación:**
- El sistema valida formato de correo y fortaleza mínima de contraseña.
- No permite registrar correos duplicados.
- Al registrarse exitosamente, el usuario queda autenticado.

**Puntos:** 3 | **Prioridad:** Alta | **RF asociado:** RF-01

**Mockup:**

<img width="265" height="573" alt="image" src="https://github.com/user-attachments/assets/5cfb5782-1891-4b1e-9db2-8efaf361bc68" />
---

### HU-02 — Edición de perfil
**Como** usuario registrado, **quiero** editar mis datos personales, **para** mantener actualizada mi información en el sistema.

**Criterios de aceptación:**
- Permite modificar nombre, ubicación y contraseña.
- Requiere confirmación de contraseña actual para cambios sensibles.

**Puntos:** 2 | **Prioridad:** Media | **RF asociado:** RF-01

**Mockup:**

<img width="265" height="571" alt="image" src="https://github.com/user-attachments/assets/47cd0a8e-0b93-4d52-8487-9a7889e50746" />


---

### HU-03 — Búsqueda de productos
**Como** usuario, **quiero** buscar productos por nombre, marca o categoría, **para** encontrar rápidamente lo que necesito comparar.

**Criterios de aceptación:**
- La búsqueda soporta texto parcial (autocompletado).
- Los resultados muestran nombre, marca, presentación e imagen.

**Puntos:** 5 | **Prioridad:** Alta | **RF asociado:** RF-02

**Mockup:**

<img width="265" height="568" alt="image" src="https://github.com/user-attachments/assets/4a83bf00-7783-4928-8d2e-3371afad713d" />


---

### HU-04 — Comparación de precios entre supermercados
**Como** usuario, **quiero** comparar el precio de un producto entre distintos supermercados, **para** decidir dónde comprarlo más barato.

**Criterios de aceptación:**
- Se muestra el precio y fecha de actualización por cada supermercado.
- Si un precio tiene más de 30 días de antigüedad, se marca como "posiblemente desactualizado".

**Puntos:** 5 | **Prioridad:** Alta | **RF asociado:** RF-03

**Mockup:**

<img width="261" height="565" alt="image" src="https://github.com/user-attachments/assets/79ec30a3-a5b1-4ee3-8437-852ef6cde9e6" />


---

### HU-05 — Consultar el precio más bajo
**Como** usuario, **quiero** ver el precio más bajo disponible de un producto, **para** ahorrar tiempo en la decisión de compra.

**Criterios de aceptación:**
- Los resultados de la comparación se ordenan de menor a mayor precio por defecto.
- El precio más bajo se resalta visualmente.

**Puntos:** 2 | **Prioridad:** Alta | **RF asociado:** RF-04

**Mockup:**

<img width="261" height="565" alt="image" src="https://github.com/user-attachments/assets/fd8f3f72-e8db-471b-ad5b-5e5726fa83dd" />


---

### HU-06 — Gestión de listas de mercado
**Como** usuario, **quiero** crear una lista de mercado y agregar, eliminar o modificar productos en ella, **para** organizar mi compra antes de ir al supermercado.

**Criterios de aceptación:**
- Permite crear múltiples listas con nombre propio.
- Permite modificar cantidad de cada producto en la lista.

**Puntos:** 5 | **Prioridad:** Alta | **RF asociado:** RF-05

**Mockup:**

<img width="132" height="287" alt="image" src="https://github.com/user-attachments/assets/f666fa91-4303-481f-bcbb-39d528732693" />


---

### HU-07 — Cálculo de valor y ahorro de la lista
**Como** usuario, **quiero** ver el valor total estimado de mi lista según el supermercado y cuánto ahorraría eligiendo el más económico, **para** optimizar mi presupuesto de compra.

**Criterios de aceptación:**
- Calcula el total sumando el precio vigente de cada producto por supermercado.
- Muestra el ahorro en pesos y porcentaje respecto al supermercado más costoso.

**Puntos:** 8 | **Prioridad:** Media | **RF asociado:** RF-06

**Mockup:**

<img width="131" height="288" alt="image" src="https://github.com/user-attachments/assets/c5c55679-9354-4906-9a27-4a44f3b283c3" />

---

### HU-08 — Registro colaborativo de precios
**Como** usuario, **quiero** registrar el precio de un producto que encontré en un supermercado, adjuntando una foto como evidencia, **para** contribuir a mantener la información actualizada.

**Criterios de aceptación:**
- Permite adjuntar una imagen como evidencia (opcional pero recomendada).
- El precio queda en estado "pendiente" hasta ser validado.

**Puntos:** 5 | **Prioridad:** Alta | **RF asociado:** RF-07

**Mockup:**

<img width="131" height="288" alt="image" src="https://github.com/user-attachments/assets/6b366a98-e6d1-4905-9209-d59b47d36ee7" />

---

### HU-09 — Validación de precios (administrador)
**Como** administrador, **quiero** revisar los precios reportados por los usuarios y aceptarlos o rechazarlos, **para** garantizar la calidad de la información del sistema.

**Criterios de aceptación:**
- Lista los precios pendientes con evidencia adjunta.
- Al aprobar, el precio pasa a estar visible en las comparaciones; al rechazar, se descarta y se notifica al usuario.

**Puntos:** 5 | **Prioridad:** Alta | **RF asociado:** RF-08

---

### HU-10 — Creación de alertas de precio
**Como** usuario, **quiero** establecer una alerta para un producto cuando alcance un precio determinado, **para** enterarme apenas sea conveniente comprarlo.

**Criterios de aceptación:**
- Permite definir producto y precio objetivo.
- Envía notificación automática cuando un precio aprobado cumple la condición.

**Puntos:** 5 | **Prioridad:** Media | **RF asociado:** RF-09

---

### HU-11 — Gestión de alertas
**Como** usuario, **quiero** consultar, modificar y eliminar mis alertas de precio, **para** mantener actualizadas mis preferencias de compra.

**Criterios de aceptación:**
- Lista todas las alertas activas del usuario.
- Permite editar el precio objetivo o eliminar la alerta.

**Puntos:** 3 | **Prioridad:** Media | **RF asociado:** RF-10

---

### HU-12 — Supermercados cercanos
**Como** usuario, **quiero** consultar los supermercados cercanos a mi ubicación, **para** saber dónde puedo comprar sin desplazarme lejos.

**Criterios de aceptación:**
- Usa la geolocalización del dispositivo (o ubicación configurada en el perfil).
- Muestra nombre, dirección y distancia aproximada, ordenados por cercanía.

**Puntos:** 5 | **Prioridad:** Media | **RF asociado:** RF-11

---

### HU-13 — Visualización en mapa
**Como** usuario, **quiero** visualizar los supermercados en un mapa interactivo, **para** ubicarlos geográficamente y elegir el más conveniente.

**Criterios de aceptación:**
- El mapa muestra marcadores por cada supermercado cercano.
- Al seleccionar un marcador, se muestra la información del supermercado.

**Puntos:** 3 | **Prioridad:** Baja | **RF asociado:** RF-12