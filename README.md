# RegistroApp: Control de Asistencia QR

Aplicación frontend de una sola página (SPA) y despliegue híbrido orientada a la optimización del control de asistencia estudiantil. Este proyecto permite a los usuarios registrar su presencia en clases o eventos de manera autónoma y en tiempo real mediante el escaneo de un código QR.

## Stack Tecnológico

El proyecto está desarrollado bajo una arquitectura moderna de componentes web y empaquetado móvil:

* **Framework Core:** Angular
* **UI/UX Framework:** Ionic Framework
* **Lenguaje:** TypeScript
* **Empaquetado Nativo:** Capacitor
* **Estilos:** SCSS / CSS Global

## Características Principales

* **Escaneo de Códigos QR:** Integración de lectura de códigos bidimensionales para la validación instantánea de credenciales.
* **Arquitectura Híbrida:** Código base único (Angular) optimizado para compilarse tanto como aplicación web (SPA) como aplicación móvil nativa (iOS/Android) utilizando Capacitor.
* **Interfaz Responsiva:** Diseño de componentes adaptables a diferentes tamaños de pantalla mediante la grilla y utilidades visuales de Ionic.

## Instalación y Despliegue Local

Para ejecutar este proyecto en un entorno de desarrollo local, asegúrate de tener [Node.js](https://nodejs.org/) e [Ionic CLI](https://ionicframework.com/docs/cli) instalados en tu sistema.

1. Clona el repositorio:
   ```bash
   git clone [https://github.com/fsandovalva-dev/RegistroApp.git](https://github.com/fsandovalva-dev/RegistroApp.git)
   ```
2. Instala las dependencias de Node:
   ```bash
   npm install
   ```
3. Levanta el servidor de desarrollo local:
   ```bash
   ionic serve
   ```
La aplicación se abrirá automáticamente en tu navegador por defecto en http://localhost:8100.
