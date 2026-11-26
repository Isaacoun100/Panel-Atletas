# 🏅 Panel de Atletas

<div align="center">

**Sistema integral para la administración, seguimiento y gestión de atletas y disciplinas deportivas.**

[![Angular](https://img.shields.io/badge/Angular-20-dd0031?logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-3ecf8e?logo=supabase&logoColor=white)](https://supabase.com/)
[![HTML](https://img.shields.io/badge/HTML-e34f26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-1572b6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)

</div>

## 📋 Descripción

**Panel de Atletas** es una aplicación web desarrollada con Angular para centralizar la información de atletas, administradores y disciplinas deportivas.

La plataforma ofrece interfaces diferenciadas para administradores y atletas, permitiendo gestionar registros, actualizar perfiles, administrar roles, revisar información deportiva y exportar reportes.

---

## ✨ Funcionalidades principales

### 👨‍💼 Administradores

- Inicio de sesión seguro.
- Visualización de un panel general con información relevante.
- Gestión de atletas:
  - Registrar atletas manualmente.
  - Buscar por nombre o cédula.
  - Filtrar por disciplina, edad y sexo.
  - Ver información detallada.
  - Editar los datos del atleta.
  - Eliminar atletas.
- Gestión de administradores y roles.
- Invitación de nuevos administradores.
- Administración del perfil propio.
- Cambio de contraseña.
- Administración de disciplinas deportivas y recreativas.
- Activación o desactivación de disciplinas.
- Visualización de la cantidad de atletas por disciplina.
- Exportación de atletas seleccionados a:
  - PDF
  - Excel
  - Word
- Carga y administración de archivos.
- Visualización de fotografías de perfiles y avatares.
- Diseño adaptable con modo claro y modo oscuro.
- Protección de rutas para usuarios no autenticados.

### 🏃 Atletas

- Inicio de sesión con credenciales.
- Acceso a una vista personalizada.
- Consulta y actualización de información personal.
- Cambio de contraseña.
- Administración de fotografía de perfil.
- Consulta de datos asociados a su cuenta.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **Angular** | Framework principal para la construcción de la interfaz |
| **TypeScript** | Lógica de componentes, servicios y tipado |
| **HTML** | Estructura de las vistas y plantillas |
| **CSS** | Diseño visual y estilos de la interfaz |
| **Angular Router** | Navegación y rutas protegidas |
| **Angular Forms** | Formularios reactivos y manejo de datos |
| **Supabase** | Backend, autenticación, almacenamiento y datos |
| **jsPDF** | Generación de reportes PDF |
| **html2canvas** | Conversión de contenido HTML para exportación |
| **XLSX** | Exportación de información a Excel |
| **Azure Static Web Apps** | Despliegue de la aplicación |
| **GitHub Actions** | Automatización de integración y despliegue |

---

## 🧩 Composición del proyecto

```text
Panel-Atletas/
├── .github/             # Configuración y workflows
├── public/              # Recursos públicos
├── src/                 # Código fuente de Angular
│   ├── app/             # Componentes, servicios y rutas
│   ├── assets/          # Recursos gráficos
│   └── environments/    # Configuración de entornos
├── supabase/            # Configuración relacionada con Supabase
├── angular.json         # Configuración de Angular
├── package.json         # Dependencias y scripts
└── tsconfig.json        # Configuración de TypeScript
```

---

## 🚀 Instalación y ejecución

### Requisitos previos

- Node.js 18 o superior
- npm
- Angular CLI
- Una cuenta y proyecto configurado en Supabase

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/Isaacoun100/Panel-Atletas.git
cd Panel-Atletas
```

### 2️⃣ Instalar dependencias

```bash
npm install
```

### 3️⃣ Configurar variables de entorno

Crea o configura los archivos de entorno de Angular con los datos de tu proyecto de Supabase:

```typescript
export const environment = {
  production: false,
  supabaseUrl: 'TU_SUPABASE_URL',
  supabaseKey: 'TU_SUPABASE_ANON_KEY'
};
```

> ⚠️ No publiques claves privadas o configuraciones sensibles en el repositorio. Utiliza variables de entorno o secretos de GitHub para credenciales privadas.

### 4️⃣ Ejecutar en desarrollo

```bash
npm start
```

O utilizando Angular CLI:

```bash
ng serve
```

Después, abre:

```text
http://localhost:4200
```

### 5️⃣ Generar una versión de producción

```bash
npm run build
```

Los archivos generados estarán disponibles en el directorio de salida configurado por Angular.

---

## 🔐 Acceso y seguridad

La aplicación utiliza autenticación para diferenciar las capacidades de administradores y atletas.

- Los usuarios deben iniciar sesión para acceder a las áreas protegidas.
- Los accesos no autorizados pueden ser redirigidos a la pantalla de inicio de sesión.
- Las solicitudes autenticadas utilizan tokens de acceso.
- Los endpoints y permisos deben administrarse desde Supabase.
- Las rutas sensibles deben protegerse tanto en la interfaz como en el backend.

---

## 📊 Exportación de reportes

El sistema permite exportar la información de los atletas seleccionados.

Los reportes pueden incluir:

- Nombre completo.
- Cédula.
- Fecha de nacimiento.
- Edad.
- Género.
- Estado.
- Disciplina.
- Tipo de disciplina.
- Información de contacto.
- Datos del encargado legal cuando corresponda.
- Nombre del administrador que realiza la exportación.

Los formatos disponibles son PDF, Excel y Word.

---

## 📱 Diseño responsivo

Panel de Atletas está diseñado para funcionar en diferentes tamaños de pantalla:

- Escritorio.
- Tablets.
- Dispositivos móviles.

También incluye soporte para tema claro y tema oscuro.

---

## 🤝 Autores

Este proyecto fue desarrollado por:

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/Isaacoun100">
        <img src="https://avatars.githubusercontent.com/u/51173904?v=4" width="100px;" alt="Isaac Herrera Monge"/>
        <br />
        <sub><b>Isaac Herrera Monge</b></sub>
      </a>
      <br />
      <sub><code>@Isaacoun100</code></sub>
    </td>
    <td align="center">
      <a href="https://github.com/LuisArrietaV">
        <img src="https://avatars.githubusercontent.com/u/150190526?v=4" width="100px;" alt="Luis Arrieta"/>
        <br />
        <sub><b>Luis Arrieta</b></sub>
      </a>
      <br />
      <sub><code>@LuisArrietaV</code></sub>
    </td>
    <td align="center">
      <a href="https://github.com/Oseec">
        <img src="https://avatars.githubusercontent.com/u/113547766?v=4" width="100px;" alt="Isaac Gamboa"/>
        <br />
        <sub><b>Isaac Gamboa</b></sub>
      </a>
      <br />
      <sub><code>@Oseec</code></sub>
    </td>
  </tr>
</table>

---

## 🔗 Enlaces

- 📦 [Repositorio](https://github.com/Isaacoun100/Panel-Atletas)
- 🐛 [Reportar un problema](https://github.com/Isaacoun100/Panel-Atletas/issues)
- 🔀 [Pull requests](https://github.com/Isaacoun100/Panel-Atletas/pulls)

---

## 📄 Licencia

Actualmente el repositorio no incluye un archivo de licencia. Se recomienda añadir una licencia antes de distribuir el proyecto públicamente.

---

<div align="center">

**Desarrollado con dedicación para mejorar la administración deportiva.** 🏅

</div>
