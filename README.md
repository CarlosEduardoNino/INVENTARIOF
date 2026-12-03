# Sistema de inventario — Frontend

Interfaz web para un sistema de gestión de inventario, desarrollada con **Vue 3 y Vite**. Este repositorio contiene la aplicación cliente y consume una API REST construida con Node.js, Express y MongoDB.

## Arquitectura del proyecto

El sistema está separado en dos repositorios:

| Componente | Tecnología | Repositorio |
|---|---|---|
| Frontend | Vue 3, Vite, Axios, Pinia | [INVENTARIOF](https://github.com/CarlosEduardoNino/INVENTARIOF) |
| Backend | Node.js, Express, MongoDB, Mongoose | [INVENTARIO](https://github.com/CarlosEduardoNino/INVENTARIO) |

El cliente Axios está configurado para consumir la API desplegada en Render bajo el prefijo `/api`. Las rutas del backend incluyen artículos, categorías, movimientos, terceros y usuarios. La autenticación utiliza el encabezado `x-token`.

## Módulos de interfaz

La estructura incluye vistas para:

- Inicio de sesión y registro.
- Panel principal.
- Artículos y categorías.
- Clientes y proveedores.
- Entradas y salidas.
- Devoluciones.
- Usuarios.

## Tecnologías

- **Vue 3** — interfaz basada en componentes.
- **Vite 5** — servidor de desarrollo y compilación.
- **Vue Router** — navegación.
- **Pinia** — gestión de estado.
- **Axios** — comunicación HTTP con la API.
- **Quasar, Vuetify, Bootstrap y Tailwind CSS** — herramientas de interfaz y estilos.
- **Leaflet, GSAP y SweetAlert2** — bibliotecas adicionales incluidas en las dependencias.

## Estructura

```text
INVENTARIOF/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── plugins/       # Configuración de Axios
│   ├── routes/        # Rutas de navegación
│   ├── services/      # Funciones para consumir la API
│   ├── stores/        # Estado de usuario
│   ├── views/         # Vistas de la aplicación
│   ├── App.vue
│   └── main.js
├── index.html
├── vite.config.js
└── package.json
```

## Requisitos

- Node.js compatible con Vite 5.
- npm.
- API backend disponible y configurada.

## Instalación y ejecución

```bash
git clone https://github.com/CarlosEduardoNino/INVENTARIOF.git
cd INVENTARIOF
npm install
npm run dev
```

Para compilar la aplicación:

```bash
npm run build
npm run preview
```

## Configuración de API

La configuración de Axios se encuentra en `src/plugins/axios.js`. Actualmente utiliza una URL de API desplegada y agrega el token guardado en el navegador mediante el encabezado `x-token`.

Si ejecutas tu propio backend, cambia la URL base por la dirección de tu API. No incluyas credenciales ni secretos en el código fuente.

## Estado

Proyecto frontend en desarrollo. La estructura y la configuración de consumo de API fueron identificadas en el código. La correcta operación de todos los módulos debe validarse ejecutando la aplicación y probando cada flujo con el backend.

## Autor

**Carlos Eduardo Niño Ferreira**

- [Perfil de GitHub](https://github.com/CarlosEduardoNino)
- [Backend INVENTARIO](https://github.com/CarlosEduardoNino/INVENTARIO)
