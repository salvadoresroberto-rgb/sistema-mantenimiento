# 🔧 Sistema de Gestión de Mantenimiento GMP

Sistema web de gestión de mantenimiento farmacéutico con sincronización en tiempo real multi-dispositivo.

[![Deploy](https://img.shields.io/badge/deploy-ready-brightgreen)](https://github.com)
[![Firebase](https://img.shields.io/badge/firebase-enabled-orange)](https://firebase.google.com)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

---

## 🌟 Características Principales

### ✅ Gestión de Mantenimiento
- **Informe de actividades** de las últimas 48 horas
- **Vista detallada completa** de cada actividad con todos los campos
- **Tipos de mantenimiento:** Preventivo, Correctivo, Emergencia, Instalación
- **Estados de trabajo:** Resuelto, En Progreso, No Resuelto
- **Validación inteligente** de campos según tipo y estado

### ✅ Sincronización en Tiempo Real
- **Firebase Realtime Database** - Actualización instantánea
- **Multi-dispositivo** - PC, Android, iOS, Tablets
- **Tiempo de sincronización** < 1 segundo
- **Funciona offline** - Sincroniza cuando hay conexión

### ✅ Vista Detallada Completa
Cada actividad muestra **TODOS los campos** del formulario:
- Fecha, horarios, tiempo total
- Mecánico y equipo
- Tipo y estado del trabajo
- **Descripción completa** del trabajo realizado
- **Resultados obtenidos**
- **Repuestos/recambios** utilizados
- **Recomendaciones** para futuras intervenciones
- Fecha de registro y ID de trazabilidad

---

## 🚀 Despliegue Rápido

### GitHub Pages

```bash
# 1. Clonar repositorio
git clone https://github.com/TU-USUARIO/sistema-mantenimiento-gmp.git
cd sistema-mantenimiento-gmp

# 2. Editar Firebase config en index.html (líneas 1572-1580)

# 3. Subir a GitHub
git add .
git commit -m "Configurar Firebase"
git push origin main

# 4. Activar GitHub Pages
# Settings → Pages → Source: main → / (root) → Save
```

**URL:** `https://TU-USUARIO.github.io/sistema-mantenimiento-gmp/`

### Netlify

**Opción 1 - Drag & Drop:**
1. Arrastra carpeta completa a [app.netlify.com/drop](https://app.netlify.com/drop)

**Opción 2 - CLI:**
```bash
npm install -g netlify-cli
netlify deploy --prod
```

---

## ⚙️ Configuración Firebase (5 minutos)

### 1. Crear Proyecto

```
https://console.firebase.google.com
→ "Add project"
→ Nombre: mantenimiento-gmp
→ Continue → Create project
```

### 2. Crear Realtime Database

```
Build → Realtime Database → Create Database
→ Ubicación: us-central1
→ Start in test mode
```

### 3. Obtener Configuración

```
Project Settings ⚙️ → General → Your apps
→ Click Web icon (</>)
→ Copy firebaseConfig
```

### 4. Editar index.html

Reemplaza líneas **1572-1580**:

```javascript
const firebaseConfig = {
    apiKey: "AIzaSy...",                    // TU KEY AQUÍ
    authDomain: "tu-app.firebaseapp.com",   // TU DOMAIN
    databaseURL: "https://tu-app.firebaseio.com", // TU URL
    projectId: "tu-app",
    storageBucket: "tu-app.appspot.com",
    messagingSenderId: "123456789",
    appId: "1:123456789:web:abc123"
};
```

¡Listo! El sistema está funcionando.

---

## 👤 Usuarios Demo

### Administradores
```
Usuario: admin1 a admin5
Contraseña: admin123
```

### Mecánicos
```
Usuario: mec1 a mec20
Contraseña: mec123
```

---

## 📱 Uso Multi-Dispositivo

### PC
1. Abrir URL del sistema
2. Login
3. Usar normalmente

### Android
1. Abrir en **Chrome for Android**
2. Login con mismas credenciales
3. Opcional: Menú (⋮) → "Agregar a pantalla de inicio"

### Sincronización Automática
- Cambio en dispositivo A → Actualización automática en dispositivo B
- **Tiempo:** < 1 segundo
- **Sin refrescar** página

---

## 🎯 Validación de Horas

### Hora de Inicio

| Tipo | Estado | ¿Obligatoria? |
|------|--------|---------------|
| Correctivo | Cualquiera | ✅ SÍ |
| Emergencia | Cualquiera | ✅ SÍ |
| Preventivo | Cualquiera | ❌ NO |

### Hora de Fin

| Tipo | Estado | ¿Obligatoria? |
|------|--------|---------------|
| Correctivo | Resuelto | ✅ SÍ |
| Correctivo | En Progreso | ❌ NO |
| Emergencia | Resuelto | ✅ SÍ |
| Emergencia | En Progreso | ❌ NO |
| Preventivo | Cualquiera | ❌ NO |

**Ejemplo:** Reparación en progreso
```
Tipo: Correctivo
Estado: En Progreso
Hora Inicio: 14:30 ← Obligatorio
Hora Fin: [vacío]  ← Opcional (aún trabajando)
✅ Guardado exitoso
```

---

## 📊 Estructura del Proyecto

```
sistema-mantenimiento-gmp/
│
├── index.html           # Aplicación completa (archivo único)
├── README.md            # Esta documentación
└── .gitignore          # Archivos a ignorar (opcional)
```

---

## 🔒 Seguridad para Producción

⚠️ **IMPORTANTE:** Reglas por defecto son ABIERTAS (solo desarrollo)

### Cambiar Reglas Firebase:

```json
{
  "rules": {
    "reports": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "partsRequests": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

### Activar Autenticación:

1. Firebase Console → Build → Authentication
2. Get started
3. Email/Password → Enable
4. Actualizar código de login

---

## 🛠️ Desarrollo Local

```bash
# Python
python -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

Abrir: `http://localhost:8000`

---

## 📈 Tecnologías

- HTML5 + CSS3 + JavaScript ES6+
- Firebase Realtime Database
- Chart.js 4.4.0
- SheetJS 0.18.5
- PWA (Service Worker + Manifest)

---

## 🐛 Troubleshooting

### No sincroniza
```javascript
// En consola (F12)
console.log(firebase.apps.length); // Debe ser > 0
```
**Solución:** Verifica configuración Firebase

### No aparecen actividades
**Problema:** Solo muestra últimas 48 horas
**Solución:** Verifica fecha del reporte

### Error al guardar
**Problema:** Campos obligatorios vacíos
**Solución:** Revisa validación de horas según tipo/estado

---

## 📝 Changelog

### v2.2.0 (2024-12-28)
- ✅ Vista detallada completa con TODOS los campos
- ✅ Muestra: Descripción, Resultados, Repuestos, Recomendaciones
- ✅ Validación inteligente de horas

### v2.0.0 (2024-12-28)
- ✅ Sincronización Firebase tiempo real
- ✅ Multi-dispositivo PC + Android

---

## 🤝 Contribuir

1. Fork el proyecto
2. Crea rama (`git checkout -b feature/mejora`)
3. Commit (`git commit -m 'Agregar mejora'`)
4. Push (`git push origin feature/mejora`)
5. Pull Request

---

## 📄 Licencia

MIT License - Ver [LICENSE](LICENSE)

---

## 🙏 Créditos

- [Firebase](https://firebase.google.com)
- [Chart.js](https://www.chartjs.org)
- [SheetJS](https://sheetjs.com)

---

**Desarrollado con ❤️ para equipos de mantenimiento GMP**
