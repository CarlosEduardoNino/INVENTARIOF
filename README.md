# Interfaz de gestión de inventario

Aplicación frontend desarrollada con **Vue 3 y Vite** para una interfaz de gestión comercial. El código está organizado en vistas, componentes, rutas, servicios y estado de usuario.

## Módulos identificados

La estructura del proyecto incluye vistas para:

- Inicio de sesión y registro.
- Panel de inicio.
- Artículos y categorías.
- Clientes y proveedores.
- Entradas y salidas.
- Devoluciones.
- Usuarios.

La aplicación también incluye un cliente HTTP basado en Axios y gestión de estado con Pinia. La disponibilidad de cada operación depende de la configuración del proyecto y de los servicios/API a los que se conecte.

## Tecnologías

- **Vue 3** — interfaz basada en componentes.
- **Vite 5** — servidor de desarrollo y compilación.
- **Vue Router** — navegación entre vistas.
- **Pinia** — gestión de estado.
- **Axios** — solicitudes HTTP.
- **Quasar, Vuetify, Bootstrap y Tailwind CSS** — herramientas de interfaz y estilos.
- **Leaflet, GSAP y SweetAlert2** — bibliotecas adicionales incluidas en las dependencias.

## Estructura

```text
INVENTARIOF/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── plugins/
│   ├── routes/
│   ├── services/
│   ├── stores/
│   ├── views/
│   ├── App.vue
│   └── main.js
├── index.html
├── vite.config.js
└── package.json
```

## Requisitos

- Node.js (versión compatible con Vite 5).
- npm.

## Instalación y ejecución

1. Clona el repositorio:

   ```bash
   git clone https://github.com/CarlosEduardoNino/INVENTARIOF.git
   cd INVENTARIOF
   ```

2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:

   ```bash
   npm run dev
   ```

4. Para generar la versión de producción:

   ```bash
   npm run build
   ```

5. Para previsualizar la compilación:

   ```bash
   npm run preview
   ```

## Configuración de API

La comunicación HTTP se centraliza en `src/services/apiClient.js`. Revisa ese archivo y la configuración de rutas antes de ejecutar la aplicación junto con un backend. No publiques direcciones privadas, tokens ni credenciales.

## Estado del proyecto

Repositorio frontend en desarrollo. La documentación refleja las vistas, carpetas y dependencias identificadas en el código. No se afirma que este repositorio esté conectado al backend `INVENTARIO`; esa integración debe verificarse mediante la configuración y las pruebas de ejecución.

## Autor

**Carlos Eduardo Niño Ferreira**

- GitHub: [@CarlosEduardoNino](https://github.com/CarlosEduardoNino)
- Portafolio de proyectos: [github.com/CarlosEduardoNino](https://github.com/CarlosEduardoNino)
