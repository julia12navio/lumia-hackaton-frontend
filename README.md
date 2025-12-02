# Frontend Web3 Hackathon 🚀

Una aplicación web moderna construida con **React 18**, **TypeScript** y **Vite** que permite a los usuarios monitorear su consumo de energía, gestionar alertas de presupuesto y administrar su cartera de criptomonedas (BSV).

## 📋 Descripción del Proyecto

Esta es una aplicación frontend para un sistema de monitoreo de energía integrado con tecnología blockchain. Los usuarios pueden:

- 📊 Visualizar gráficos interactivos de consumo de energía y precios
- 🔔 Crear y gestionar alertas de presupuesto y consumo
- 💰 Ver su balance en euros y satoshis (BSV)
- 👤 Administrar su perfil de usuario
- 📱 Acceder a un historial de alertas disparadas

## 🛠️ Tecnologías Utilizadas

### Core Framework
- **React 18** - Librería de UI basada en componentes
- **TypeScript** - Tipado estático para JavaScript
- **Vite** - Bundler y dev server ultrarrápido
- **React Router DOM** - Enrutamiento del lado del cliente

### UI & Styling
- **Tailwind CSS** - Framework de CSS utility-first
- **shadcn/ui** - Componentes de UI accesibles y personalizables
- **Lucide React** - Iconos SVG de alta calidad

### Data Visualization
- **Recharts** - Librería de gráficos reactivos para React
- **Chart.js compatible** - Visualización de datos de consumo

### State Management & Context
- **React Context API** - Manejo de estado global
- **Custom Hooks** - Lógica reutilizable en componentes

### Herramientas de Desarrollo
- **ESLint** - Linter para código JavaScript/TypeScript
- **PostCSS** - Procesamiento de CSS
- **Tailwind Merge** - Manejo inteligente de clases CSS
- **clsx** - Utilidad para construcción de clases CSS condicionales

## 📦 Instalación

### Requisitos Previos
- **Node.js** 16.x o superior
- **npm** o **yarn** como gestor de paquetes

### Pasos de Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/olixva/hackaton_web3_frontend.git
cd frontend-app-hackaton
```

2. **Instalar dependencias**
```bash
npm install
```

3. **Iniciar el servidor de desarrollo**
```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:5173`

## 🚀 Scripts Disponibles

```bash
# Iniciar servidor de desarrollo con HMR
npm run dev

# Compilar para producción
npm run build

# Previsualizar la compilación de producción
npm run preview

# Ejecutar linter
npm run lint

# Ejecutar linter con --fix
npm run lint:fix
```
## 🔌 API Integration

La aplicación se conecta a un backend en `https://hackaton-web3-backend.vercel.app`


Repositorio de GitHub del backend: https://github.com/olixva/hackaton_web3_backend

## 🔐 Configuración de Usuario

El proyecto utiliza un ID de usuario de prueba. Para usar tu propio usuario, modifica la constante en `src/constants.ts`:

```typescript
export class Constants {
  static userId = "TU_USER_ID_AQUI";
  static API_URL = "https://tu-api-url.com";
}
```
