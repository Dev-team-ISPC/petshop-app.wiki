# 🐾 Documentación Técnica - PetShop App

Bienvenido a la documentación oficial del sistema de gestión PetShop. Este proyecto ha sido desarrollado como parte del módulo "Programador Web" del ISPC por el equipo **dev-team**.

## Vista General
La aplicación permite centralizar la gestión de mascotas y la venta de productos en una plataforma web moderna, eliminando la dependencia de registros físicos y mejorando la experiencia tanto del cliente como de la veterinaria.



## Arquitectura y Tecnologías
El sistema utiliza una arquitectura desacoplada (Frontend y Backend independientes):

* **Frontend:** Angular 21 + Bootstrap 5 (Diseño responsive 320px - 1920px).
* **Backend:** Django + Django REST Framework (API REST).
* **Base de Datos:** MySQL.
* **Seguridad:** Uso de variables de entorno (`.env`) para proteger credenciales.


## Diseño de la base de datos
Para garantizar la integridad de la información y la escalabilidad del sistema PetShop, se han definido los siguientes modelos:
1. **Diagrama Entidad-Relación (DER)**
Este diagrama describe las entidades principales del sistema y sus relaciones lógicas (1:N), permitiendo visualizar cómo se vinculan los usuarios con sus mascotas y los productos con sus categorías.
![Diagrama DER](https://raw.githubusercontent.com/Dev-team-ISPC/petshop-app/main/backend/DER.jpg)

2. **Modelo Relacional (Esquema de Tablas)**
Detalle técnico de la implementación en MySQL, especificando tipos de datos, claves primarias (PK) y claves foráneas (FK). Este modelo incluye las tablas para la gestión de turnos y el historial de vacunación.
![Modelo Relacional](https://raw.githubusercontent.com/Dev-team-ISPC/petshop-app/main/backend/Modelo%20Relacional.jpg)


##  Funcionalidades Principales
1.  **Gestión de Mascotas:** Registro completo (especie, raza, edad, peso).
2.  **Catálogo y Compras:** Carrito de compras con cálculo de total y validación de stock.(PROXIMAMENTE)
3.  **Sistema de Usuarios:** Registro seguro con validación de email y acceso por roles (Cliente).
4.  **Contacto:** Formulario validado para soporte institucional.



##  Configuración Rápida 

### Backend
1. Instalar dependencias: `pip install -r requirements.txt`
2. Configurar archivo `.env` basado en `.env_modelo`.
3. Ejecutar migraciones: `python manage.py migrate`

### Frontend
1. Instalar dependencias: `npm install`
2. Iniciar servidor de desarrollo: `ng serve`



##  Equipo de Desarrollo
* LAUTARO NAHUEL ANCILLOTTI
* CLAUDIO NICOLAS AUDICIO
* ELIZABETH NORMA J. CHIALVA
* LAURA MOLINA
* ADRIAN NICOLAS TELLO
* MATIAS IBARRA
* FRANCISCO JUNCO