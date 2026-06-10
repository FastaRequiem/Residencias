# LandingTEC — TecNM Campus Culiacán

Página web institucional del TecNM Campus Culiacán que centraliza información del Centro de Incubación e Innovación Empresarial (CIIE), el Centro de Innovación y Creatividad 4.0 (CIC 4.0), noticias del campus y la competencia de innovación tecnológica **InnovaTEC**.

---

## Tecnologías utilizadas

- **HTML / CSS / JavaScript** — sin frameworks, archivo único
- **Firebase Firestore** — base de datos en la nube en tiempo real
- **Firebase Authentication** — inicio de sesión con Google
- **Netlify** — hosting gratuito

---

## Secciones de la página

| Sección | Descripción |
|---|---|
| **Incubadora CIIE** | Misión, visión, valores, servicios y contacto del centro de incubación |
| **CIC 4.0** | Información del Centro de Innovación, certificaciones y alianzas estratégicas |
| **Noticias** | Últimas noticias y convocatorias del campus |
| **InnovaTEC** | Plataforma de registro y gestión de equipos para la competencia de innovación |

---

## Funcionalidades de InnovaTEC

### Registro de equipos
- Formulario para registrar nombre del equipo, proyecto, categoría, docente asesor e integrantes
- Los equipos quedan almacenados en Firestore y son visibles para todos en tiempo real
- Base de datos de proyectos con búsqueda por texto y filtros por categoría

### Registro de docentes asesores
- Los administradores pueden agregar nuevos docentes desde un modal
- Los docentes nuevos quedan disponibles inmediatamente en el selector del formulario de registro
- Persistencia en Firestore

### Sistema de solicitudes para unirse a equipos
- Los usuarios pueden enviar una solicitud para unirse a un equipo existente
- El líder del equipo recibe una notificación en tiempo real
- El líder puede aceptar o rechazar la solicitud directamente desde su panel
- Si se acepta, el solicitante se agrega automáticamente a los integrantes del proyecto
- El solicitante puede ver el estado de su solicitud (Pendiente / Aceptado / Rechazado)

### Panel de administración
- Editar proyectos: cambiar integrantes y docente asesor asignado
- Eliminar proyectos y docentes
- Ver y gestionar todas las solicitudes pendientes de cualquier equipo

---

## Roles de usuario

| Rol | Acceso |
|---|---|
| **Sin sesión** | Solo lectura — puede ver proyectos y docentes |
| **Usuario** | Puede registrar equipos y enviar solicitudes para unirse |
| **Admin** | Acceso completo: editar, eliminar, gestionar solicitudes y registrar docentes |

### Asignar rol de administrador

El rol se asigna manualmente en Firestore:

1. Ir a **Firebase Console → Firestore Database → colección `users`**
2. Abrir el documento del usuario a promover
3. Cambiar el campo `role` de `user` a `admin`

---

## Estructura de datos en Firestore

```
projects/       → Equipos registrados en InnovaTEC
teachers/       → Docentes asesores agregados por administradores
requests/       → Solicitudes de alumnos para unirse a equipos
users/          → Perfiles y roles de usuarios autenticados
```

---

## Configuración de Firebase

### 1. Crear proyecto en Firebase
1. Ir a [console.firebase.google.com](https://console.firebase.google.com)
2. Crear un nuevo proyecto
3. Registrar una Web App y copiar el objeto `firebaseConfig`

### 2. Activar Firestore
- **Firestore Database → Crear base de datos → Modo de prueba**

### 3. Configurar reglas de Firestore
En **Firestore → Reglas**, publicar:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

### 4. Activar autenticación con Google
- **Authentication → Sign-in method → Google → Activar**

### 5. Autorizar dominios
En **Authentication → Settings → Authorized domains**, agregar:
- `127.0.0.1` (desarrollo local con Live Server)
- El dominio de producción (ej. `nombre.netlify.app`)

### 6. Pegar credenciales en el archivo
En `landingTEC.html`, reemplazar el objeto `firebaseConfig` con el del proyecto:

```javascript
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

---

## Desarrollo local

Requiere servir el archivo desde un servidor HTTP (no desde `file://`).

**Opción recomendada — VS Code Live Server:**
1. Instalar la extensión **Live Server** en VS Code
2. Clic derecho en `landingTEC.html` → **Open with Live Server**
3. Abrir `http://127.0.0.1:5500/landingTEC.html`

---

## Despliegue en producción

### Netlify Drop (más simple)
1. Ir a [netlify.com/drop](https://app.netlify.com/drop)
2. Arrastrar el archivo `landingTEC.html`
3. Copiar la URL generada y agregarla a los dominios autorizados en Firebase

---

## Archivos del proyecto

```
Residencias/
├── landingTEC.html     # Aplicación completa (HTML + CSS + JS en un solo archivo)
├── landing_itc.html    # Versión anterior de referencia
├── README.md           # Este archivo
└── logos/              # Imágenes y logotipos usados en la página
    ├── clie.jpg
    ├── cic.png
    ├── codesin.png
    └── siemens.svg
```

---

## Pendiente / Próximas funcionalidades

- [ ] Inicio de sesión con Microsoft (Azure AD / Teams)
- [ ] Restricción de registro de equipos solo para usuarios autenticados
- [ ] Reglas de seguridad de Firestore basadas en roles (reemplazar modo de prueba)
- [ ] Vista diferenciada para estudiantes vs. docentes
