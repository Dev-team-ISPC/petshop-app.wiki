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