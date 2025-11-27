# Nombre
## Matricula
## Lic.
## Fecha

-----------------------------------------
# Explicar
- Explicación del funcionamiento
- Modelo a usar 
- Tecnologias de desarrollo
- Estructura del modelo

```
my-react-app/
│
├── public/
│   ├── index.html             # Archivo raíz HTML
│   ├── favicon.ico            # Ícono del sitio
│   └── manifest.json          # Configuración PWA
│
├── src/
│   ├── assets/                # Imágenes, íconos y fuentes
│   │   ├── img/
│   │   ├── icons/
│   │   └── fonts/
│   │
│   ├── components/            # Componentes reutilizables
│   │   ├── Button.jsx
│   │   ├── Card.jsx
│   │   └── Navbar.jsx
│   │
│   ├── pages/                 # Páginas principales
│   │   ├── Home.jsx
│   │   ├── About.jsx
│   │   └── Contact.jsx
│   │
│   ├── layouts/               # Estructuras base (Header, Sidebar, etc.)
│   │   └── MainLayout.jsx
│   │
│   ├── hooks/                 # Custom Hooks
│   │   └── useFetch.js
│   │
│   ├── context/               # Contextos globales (useContext)
│   │   └── AppContext.jsx
│   │
│   ├── services/              # APIs o utilidades
│   │   ├── api.js
│   │   └── auth.js
│   │
│   ├── styles/                # CSS o Tailwind
│   │   ├── globals.css
│   │   └── variables.css
│   │
│   ├── App.jsx                # Componente raíz
│   ├── main.jsx               # Render principal
│   └── index.css              # Estilos globales
│
├── tests/                     # Pruebas unitarias
│   ├── App.test.js
│   └── setupTests.js
│
├── .gitignore                 # Archivos a ignorar por Git
├── package.json               # Dependencias y scripts
├── tailwind.config.js         # Configuración Tailwind         (opcional)
├── vite.config.js             # Configuración Vite
└── README.md                  # Documentación del proyecto

```
# Mongo DB
```
mkdir api && cd api
npm init -y
npm i express mongoose cors dotenv
npm i -D nodemon
```



```
root/
├─ api/                 # Backend Node/Express (MongoDB)
│  ├─ server.js
│  ├─ .env
│  └─ package.json
└─ mi-react/            # Frontend React
   ├─ src/
   │  ├─ services/api.js
   │  └─ App.jsx
   ├─ .env
   └─ package.json
```