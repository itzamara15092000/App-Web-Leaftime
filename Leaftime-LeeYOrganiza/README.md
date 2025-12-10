# Leaftime - Agenda Literaria

## 📚 Descripción

Leaftime es una aplicación web completa para gestionar tu biblioteca personal. Incluye:
- **Landing Page**: Página de presentación con información sobre la aplicación
- **Gestión de Libros**: Dashboard para agregar, editar y organizar tus libros por género

## 🚀 Estructura del Proyecto

```
new-structure/
├── client/              # Frontend React + Vite
│   ├── public/
│   │   └── assets/     # CSS, JS, imágenes y fuentes del diseño
│   ├── src/
│   │   ├── components/ # Componentes reutilizables
│   │   ├── pages/      # Páginas de la aplicación
│   │   │   ├── HomePage.jsx      # Landing page principal
│   │   │   ├── BooksPage.jsx     # Gestión de libros
│   │   │   └── LandingPage.jsx   # (legacy)
│   │   ├── hooks/      # Custom hooks
│   │   └── App.jsx     # Router principal
│   └── package.json
│
└── server/             # Backend Node.js + Express
    ├── models/         # Modelos de MongoDB
    ├── routes/         # Rutas de la API
    └── server.js       # Servidor principal
```

## 🎨 Características

### Landing Page (/)
- **Header**: Navegación sticky con logo y menú
- **Hero Section**: Banner con slider de imágenes
- **Sección Nosotros**: Información sobre Leaftime
- **Sección Libros**: Carousel con los 6 libros más relevantes por género
- **Call to Action**: Enlace para registrar libros

### Dashboard de Libros (/books)
- **Sidebar**: Filtrado por género
- **Tabla de Libros**: Lista completa con opciones de edición
- **Formulario**: Agregar/editar libros

## 🛠️ Instalación

### Prerequisites
- Node.js (v18 o superior)
- MongoDB (local o Atlas)

### Cliente (Frontend)

```bash
cd new-structure/client
npm install
npm run dev
```

El cliente se ejecutará en `http://localhost:5173`

### Servidor (Backend)

```bash
cd new-structure/server
npm install
npm start
```

El servidor se ejecutará en `http://localhost:5000`

## 📦 Tecnologías Utilizadas

### Frontend
- **React 19** - Librería UI
- **Vite** - Build tool
- **React Router DOM** - Enrutamiento
- **Axios** - Cliente HTTP
- **jQuery** - Para plugins legacy (Owl Carousel, Slick Slider)
- **Bootstrap** - Framework CSS
- **Font Awesome** - Iconos

### Backend
- **Node.js** - Runtime
- **Express** - Framework web
- **MongoDB** - Base de datos
- **Mongoose** - ODM para MongoDB
- **CORS** - Middleware de seguridad

## 🎯 Rutas de la Aplicación

| Ruta | Descripción |
|------|-------------|
| `/` | Landing page principal |
| `/books` | Dashboard de gestión de libros |

## 📝 API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/books` | Obtener todos los libros |
| POST | `/api/books` | Crear un nuevo libro |
| PUT | `/api/books/:id` | Actualizar un libro |
| DELETE | `/api/books/:id` | Eliminar un libro |

## 🎨 Estilos y Assets

Los estilos originales del template "Klassy Cafe" han sido migrados y se encuentran en:
- `client/public/assets/css/` - Archivos CSS
- `client/public/assets/js/` - Scripts jQuery y plugins
- `client/public/assets/images/` - Imágenes y recursos visuales
- `client/public/assets/fonts/` - Fuentes web

## 🔧 Configuración

### Variables de Entorno (Server)

Crea un archivo `.env` en la carpeta `server`:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/leaftime
```

## 📱 Características Responsivas

La aplicación es completamente responsive y se adapta a:
- 📱 Móviles (320px+)
- 📱 Tablets (768px+)
- 💻 Desktop (1024px+)

## 🚀 Deploy

### Frontend (Vercel/Netlify)
```bash
cd client
npm run build
# Los archivos estáticos estarán en client/dist
```

### Backend (Heroku/Railway)
```bash
cd server
# Asegúrate de tener las variables de entorno configuradas
```

## 🤝 Contribuir

1. Fork el proyecto
2. Crea tu rama de características (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto fue creado para uso educativo y personal.

## 👥 Autores

- **Tu Nombre** - Desarrollo y migración a React

## 🙏 Agradecimientos

- Template original: TemplateMo 558 Klassy Cafe
- React y Vite community
- MongoDB y Express community

---

**Nota**: Esta es una migración del frontend antiguo (HTML/jQuery) a React manteniendo todos los estilos, tipografías e imágenes originales.
