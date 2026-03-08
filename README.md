# KonciliaWeb

KonciliaWeb es una aplicación web desarrollada con Angular que permite generar historias de usuario a partir de archivos de transcripción en formato VTT (WebVTT). La aplicación proporciona una interfaz simple y accesible para subir archivos de transcripción y obtener resultados procesados desde un backend.

## Características Principales

### Generación de Historias de Usuario
- **Subida de Archivos VTT**: Permite seleccionar y subir archivos de transcripción en formato .vtt mediante una interfaz intuitiva con un botón de selección de archivos.
- **Procesamiento Automático**: Una vez subido el archivo, se envía al backend para su procesamiento, mostrando un indicador de progreso durante la operación.
- **Visualización de Resultados**: Los resultados del procesamiento se muestran en formato JSON dentro de la aplicación, permitiendo una revisión detallada de las historias generadas.

### Interfaz de Usuario
- **Diseño Material**: Utiliza Angular Material para una experiencia de usuario moderna y consistente, con componentes como tarjetas, botones y barras de progreso.
- **Responsive**: La interfaz se adapta a diferentes tamaños de pantalla, centrando el contenido principal.
- **Accesibilidad**: Cumple con estándares WCAG AA, incluyendo gestión de foco, contraste de color y atributos ARIA.

### Arquitectura Técnica
- **Standalone Components**: La aplicación utiliza componentes independientes sin módulos NgModules, siguiendo las mejores prácticas de Angular v20+.
- **Signals para Estado**: Emplea señales (signals) para la gestión de estado local, incluyendo el título, estado de carga y resultados.
- **Servicios Inyectables**: Incluye un servicio `UserStoryService` para manejar las llamadas HTTP al backend.
- **Proxy Configurado**: Durante el desarrollo, las llamadas a la API se proxyan a un servidor backend local en `http://localhost:8080`.

## Tecnologías Utilizadas

- **Angular 21**: Framework principal para el desarrollo de la aplicación.
- **Angular Material**: Biblioteca de componentes UI basada en Material Design.
- **TypeScript**: Lenguaje de programación con tipado fuerte.
- **RxJS**: Para manejo de operaciones asíncronas y observables.
- **Vitest**: Framework de pruebas unitarias.
- **Docker**: Contenedorización para despliegue.
- **Nginx**: Servidor web para servir la aplicación en producción.

## Estructura del Proyecto

```
koncilia-web/
├── src/
│   ├── app/
│   │   ├── app.ts                 # Componente principal de la aplicación
│   │   ├── app.html               # Plantilla del componente principal
│   │   ├── app.css                # Estilos del componente principal
│   │   ├── app.config.ts          # Configuración de la aplicación
│   │   ├── app.routes.ts          # Definición de rutas (vacío para SPA)
│   │   ├── app.spec.ts            # Pruebas del componente principal
│   │   └── services/
│   │       ├── user-story.ts      # Servicio para llamadas a la API
│   │       └── user-story.spec.ts # Pruebas del servicio
│   ├── index.html                 # Archivo HTML principal
│   ├── main.ts                    # Punto de entrada de la aplicación
│   ├── material-theme.scss        # Tema de Material Design
│   └── styles.css                 # Estilos globales
├── public/
│   └── favicon.ico                # Ícono de la aplicación
├── AGENTS.md                      # Guía de mejores prácticas
├── angular.json                   # Configuración de Angular CLI
├── Dockerfile                     # Configuración de Docker
├── nginx.conf                     # Configuración de Nginx
├── package.json                   # Dependencias y scripts
├── proxy.conf.json                # Configuración de proxy para desarrollo
├── README.md                      # Este archivo
└── tsconfig*.json                 # Configuraciones de TypeScript
```

## Instalación y Configuración

### Prerrequisitos
- Node.js (versión 20 o superior)
- npm (viene incluido con Node.js)
- Backend API corriendo en `http://localhost:8080` (para desarrollo)

### Instalación
1. Clona el repositorio:
   ```bash
   git clone <url-del-repositorio>
   cd koncilia-web
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:
   ```bash
   npm start
   ```

4. Abre tu navegador y navega a `http://localhost:4200`.

## Uso de la Aplicación

1. **Accede a la aplicación**: Abre `http://localhost:4200` en tu navegador.
2. **Sube un archivo VTT**: Haz clic en el botón "Subir Archivo Transcripción (.VTT)" y selecciona un archivo .vtt de tu dispositivo.
3. **Espera el procesamiento**: La aplicación mostrará una barra de progreso mientras procesa el archivo.
4. **Revisa los resultados**: Una vez completado, los resultados se mostrarán en formato JSON en la pantalla.

## Desarrollo

### Scripts Disponibles
- `npm start`: Inicia el servidor de desarrollo
- `npm run build`: Construye la aplicación para producción
- `npm run watch`: Construye la aplicación en modo watch
- `npm test`: Ejecuta las pruebas unitarias

### Configuración de Desarrollo
- **Proxy**: Las llamadas a `/api` se redirigen automáticamente a `http://localhost:8080` durante el desarrollo.
- **Hot Reload**: La aplicación se recarga automáticamente al hacer cambios en el código.

### Pruebas
Ejecuta las pruebas con:
```bash
npm test
```

## Despliegue

### Usando Docker
1. Construye la imagen:
   ```bash
   docker build -t koncilia-web .
   ```

2. Ejecuta el contenedor:
   ```bash
   docker run -p 80:80 koncilia-web
   ```

### Configuración de Producción
- La aplicación se sirve usando Nginx.
- Las llamadas a la API se proxyan al backend en `http://backend:8080`.
- El límite de tamaño de archivo está configurado en 50MB.

## API Backend

La aplicación espera un backend que proporcione el endpoint:
- `POST /api/HistoriaUsuario/upload-vtt`: Recibe un archivo FormData con el campo 'file' y devuelve un JSON con las historias de usuario procesadas.

## Mejores Prácticas Implementadas

- **TypeScript Estricto**: Uso de tipado fuerte y inferencia de tipos.
- **Componentes Standalone**: Sin uso de NgModules.
- **Signals**: Gestión de estado reactiva con señales.
- **Accesibilidad**: Cumplimiento de estándares WCAG AA.
- **Responsive Design**: Adaptable a diferentes dispositivos.
- **Separación de Responsabilidades**: Servicios dedicados para lógica de negocio.
