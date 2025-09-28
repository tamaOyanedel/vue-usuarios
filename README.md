# Proyecto Vue Usuarios

Este proyecto es una aplicación simple creada con **Vue 3 + Vite**, que muestra una tabla de usuarios con los siguientes datos:  

- Nombre  
- Apellido  
- Fecha de Nacimiento  
- Edad  

La tabla está estilizada con **Bootstrap 5**.

---

## Instalación y ejecución

### 1. Clonar el repositorio (o crear la carpeta del proyecto)

git clone <url-del-repo>
cd vue-usuarios

### 2. Instalar dependencias

npm install

### 3. Ejecutar el proyecto en modo desarrollo

npm run dev
Esto abrirá el proyecto en http://localhost:5173/.

## Estructura de carpetas

vue-usuarios/
├─ node_modules/           # Dependencias instaladas con npm
├─ public/                 # Archivos estáticos públicos
├─ src/                    # Código fuente del proyecto
│  ├─ assets/              # Imágenes, estilos o recursos estáticos
│  ├─ components/          # Componentes Vue reutilizables
│  │   └─ UsersTable.vue   # Componente con la tabla de usuarios
│  ├─ App.vue              # Componente raíz
│  ├─ main.js              # Punto de entrada de la aplicación
├─ index.html              # HTML principal
├─ package.json            # Configuración del proyecto y scripts
├─ vite.config.js          # Configuración de Vite
└─ README.md               # Documentación del proyecto

## Tecnologías utilizadas

Vue 3 - Framework de JavaScript
Vite - Herramienta de desarrollo rápida
Bootstrap 5 - Estilos CSS y componentes

## Autor

Tamara Oyanedel
Proyecto de ejemplo creado para mostrar cómo usar Vue 3 con Bootstrap para renderizar datos dinámicos en una tabla.