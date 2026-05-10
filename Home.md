# 🐾 Documentación Técnica - PetShop App

Bienvenido a la documentación oficial del sistema de gestión PetShop. Este proyecto ha sido desarrollado como parte del módulo "Programador Web" del ISPC por el equipo **dev-team**.

## 🚀 Vista General
La aplicación permite centralizar la gestión de mascotas y la venta de productos en una plataforma web moderna, eliminando la dependencia de registros físicos y mejorando la experiencia tanto del cliente como de la veterinaria.

---

## 🛠 Arquitectura y Tecnologías
El sistema utiliza una arquitectura desacoplada (Frontend y Backend independientes):

* **Frontend:** Angular + Bootstrap 5 (Diseño responsive 320px - 1920px).
* **Backend:** Django + Django REST Framework (API REST).
* **Base de Datos:** MySQL (Persistencia de datos).
* **Seguridad:** Uso de variables de entorno (`.env`) para proteger credenciales.

---

## 📋 Funcionalidades Principales
1.  **Gestión de Mascotas:** Registro completo (especie, raza, edad, peso).
2.  **Catálogo y Compras:** Carrito de compras con cálculo de total y validación de stock.
3.  **Sistema de Usuarios:** Registro seguro con validación de email y acceso por roles (Admin, Veterinario, Cliente).
4.  **Contacto:** Formulario validado para soporte institucional.

---

## 🔧 Configuración Rápida (Quick Start)

### Backend
1. Instalar dependencias: `pip install -r requirements.txt`
2. Configurar archivo `.env` basado en `.env_modelo`.
3. Ejecutar migraciones: `python manage.py migrate`

### Frontend
1. Instalar dependencias: `npm install`
2. Iniciar servidor de desarrollo: `ng serve`

---

## 👥 Equipo de Desarrollo
* LAUTARO NAHUEL ANCILLOTTI
* CLAUDIO NICOLAS AUDICIO
* ELIZABETH NORMA J. CHIALVA
* LAURA MOLINA
* ADRIAN NICOLAS TELLO
* MATIAS IBARRA
* FRANCISCO JUNCO