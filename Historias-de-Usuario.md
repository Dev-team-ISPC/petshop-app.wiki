# HU-01: Registro de usuario

| Campo | Detalle |
| :--- | :--- |
| **Historia** | Como visitante no registrado, quiero crear una cuenta con mi nombre, email y contraseña, para acceder a las funcionalidades exclusivas de la plataforma. |
| **Prioridad** | Must Have |
| **Estimación** | 5 Story Points |
| **Sprint** | Sprint 1 |

## Criterios de Aceptación

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Registro exitoso | El visitante ingresa nombre, email válido y contraseña de 8+ caracteres | Presiona Registrarse | El sistema registra la cuenta y muestra confirmación de éxito |
| **CA-02** | Email inválido | El usuario ingresa un email sin formato válido | Abandona el campo email | El sistema muestra: El formato del email debe ser válido |
| **CA-03** | Contraseña corta | El usuario ingresa una contraseña de menos de 8 caracteres | Escribe en el campo contraseña | El sistema muestra: La contraseña debe tener al menos 8 caracteres |
| **CA-04** | Campos vacíos | El usuario deja campos obligatorios en blanco | Presiona Registrarse | El sistema resalta los campos vacíos y no procesa el envío |

---

## HU-02: Inicio de sesión

| Campo | Detalle |
| :--- | :--- |
| **Historia** | Como usuario registrado, quiero iniciar sesión con mi email y contraseña, para acceder a mi panel personalizado según mi rol. |
| **Prioridad** | Must Have |
| **Estimación** | 3 Story Points |
| **Sprint** | Sprint 1 |

## Diagrama de flujo Inicio de sesión
<img width="1408" height="768" alt="diagrama-de-flujo-PetShop app" src="https://github.com/user-attachments/assets/edbae554-9997-4dbc-936e-1b8a16a36dab" />

### Criterios de Aceptación:

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Login exitoso | El usuario ingresa credenciales válidas | Presiona Iniciar sesión | El sistema redirige al dashboard del rol correspondiente |
| **CA-02** | Credenciales incorrectas | El usuario ingresa email o contraseña incorrectos | Presiona Iniciar sesión | El sistema muestra mensaje de error sin revelar cuál campo es incorrecto |
| **CA-03** | Email inválido | El usuario ingresa un email sin formato válido | Abandona el campo | El sistema muestra: El formato del email debe ser válido |
| **CA-04** | Campos vacíos | El usuario deja campos en blanco | Presiona Iniciar sesión | El sistema muestra errores de campo requerido y no procesa el envío |

---

## HU-03: Registro de mascota

| Campo | Detalle |
| :--- | :--- |
| **Historia** | Como cliente autenticado, quiero registrar los datos completos de mi mascota, para llevar un historial sanitario organizado. |
| **Prioridad** | Must Have |
| **Estimación** | 5 Story Points |
| **Sprint** | Sprint 1 |

### Criterios de aceptación:

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Registro exitoso | El usuario completa todos los campos con datos válidos | Presiona Registrar Mascota | El sistema muestra confirmación de registro exitoso |
| **CA-02** | Especie no seleccionada | El usuario no selecciona especie del desplegable | Presiona Registrar Mascota | El sistema muestra: La especie es requerida |
| **CA-03** | Edad inválida | El usuario ingresa una edad mayor a 30 años | Escribe en el campo edad | El sistema muestra: La edad debe estar entre 0 y 30 años |
| **CA-04** | Nombre corto | El usuario ingresa un nombre de 1 carácter | Abandona el campo nombre | El sistema muestra: El nombre debe tener al menos 2 caracteres |

---

## HU-04: Dashboard por rol

| Campo | Detalle |
| :--- | :--- |
| **Historia** | Como usuario autenticado, quiero ver un panel personalizado según mi rol, para acceder rápidamente a las funciones que me corresponden. |
| **Prioridad** | Must Have |
| **Estimación** | 5 Story Points |
| **Sprint** | Sprint 1 |

### Criterios de aceptación:

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Vista administrador | El usuario tiene rol admin | Accede al dashboard | El sistema muestra estadísticas de productos, mascotas y usuarios, y la tabla de productos |
| **CA-02** | Vista cliente | El usuario tiene rol cliente | Accede al dashboard | El sistema muestra sus mascotas registradas y productos recomendados |
| **CA-03** | Vista veterinario | El usuario tiene rol veterinario | Accede al dashboard | El sistema muestra la tabla de pacientes con datos de cada mascota |
| **CA-04** | Cambio de rol | El usuario está en el dashboard | Selecciona un rol diferente | La vista se actualiza inmediatamente sin recargar la página |

---

## HU-05: Consulta de catálogo de productos

| Campo | Detalle |
| :--- | :--- |
| **Historia** | Como usuario autenticado, quiero consultar el catálogo de productos disponibles con su descripción y precio, para elegir los que necesito para mi mascota. |
| **Prioridad** | Must Have |
| **Estimación** | 3 Story Points |
| **Sprint** | Sprint 1 |

### Criterios de aceptación:

| CA | Escenario | Dado que | Cuando | Entonces |
| :--- | :--- | :--- | :--- | :--- |
| **CA-01** | Catálogo con productos | Existen productos con stock mayor a cero | El usuario accede al catálogo | El sistema muestra los productos con nombre, descripción y precio |
| **CA-02** | Sin stock | Un producto tiene stock igual a cero | El usuario accede al catálogo | El producto no aparece en el listado |
| **CA-03** | Sin productos | No hay productos registrados | El usuario accede al catálogo | El sistema muestra el mensaje: No hay productos disponibles aún |