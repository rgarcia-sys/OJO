# XQUENDA — Monitor de Presión Arterial
## Guía de instalación en Android e iOS

---

## ¿Qué es XQUENDA?
XQUENDA es una Progressive Web App (PWA) para el monitoreo ambulatorio de presión arterial. Funciona completamente sin conexión a internet una vez instalada.

---

## OPCIÓN A — Instalar desde un servidor web (recomendado)

### Paso 1: Subir los archivos a un servidor con HTTPS
Sube todos los archivos de esta carpeta a cualquier servidor web:
- GitHub Pages (gratis): https://pages.github.com
- Netlify (gratis): https://netlify.com
- Vercel (gratis): https://vercel.com
- Cualquier hosting con HTTPS

La URL debe ser HTTPS (ej. https://tu-usuario.github.io/xquenda/)

### Paso 2: Instalar en Android
1. Abre Chrome en tu Android
2. Ve a la URL de tu servidor
3. Chrome mostrará automáticamente una barra: **"Agregar XQUENDA a la pantalla de inicio"**
4. Toca **"Instalar"** o **"Agregar"**
5. La app aparece como ícono en tu pantalla de inicio

### Paso 3: Instalar en iPhone/iPad
1. Abre Safari (obligatorio, no Chrome) en tu iPhone/iPad
2. Ve a la URL de tu servidor
3. Toca el botón **Compartir ↑** (cuadro con flecha hacia arriba)
4. Desplázate y toca **"Agregar a pantalla de inicio"**
5. Toca **"Agregar"** en la esquina superior derecha
6. La app aparece como ícono en tu pantalla de inicio

---

## OPCIÓN B — Servidor local en tu computadora (sin hosting)

### Requisitos: Python 3 instalado

1. Abre una terminal en la carpeta de XQUENDA
2. Ejecuta:
   ```
   python3 -m http.server 8080
   ```
3. En tu teléfono (conectado a la misma WiFi):
   - Abre Chrome/Safari
   - Ve a: http://[IP-de-tu-computadora]:8080
   - (La IP aparece en ajustes de red de tu computadora)
4. Sigue los pasos de instalación de Android o iOS arriba

---

## OPCIÓN C — Servicios de PWA a APK (Android únicamente)

Para generar un APK real instalable sin necesidad de servidor:
- **PWABuilder**: https://www.pwabuilder.com (gratuito, de Microsoft)
  1. Sube primero los archivos a un servidor HTTPS
  2. Ingresa tu URL en PWABuilder
  3. Descarga el APK para Android
  4. Instala el APK en tu teléfono

---

## Archivos incluidos

```
XQUENDA/
├── index.html      ← Aplicación principal
├── manifest.json   ← Configuración PWA
├── sw.js           ← Service Worker (modo offline)
├── icon-72.png
├── icon-96.png
├── icon-128.png
├── icon-144.png
├── icon-152.png    ← Ícono para iPhone/iPad
├── icon-192.png    ← Ícono principal Android
├── icon-384.png
├── icon-512.png    ← Ícono splash Android
└── README.md       ← Este archivo
```

---

## Funcionalidades

- ✅ Múltiples pacientes
- ✅ Registro de tomas (sistólica, diastólica, pulso, momento del día)
- ✅ Clasificación clínica en tiempo real (ACC/AHA 2017)
- ✅ Importar datos desde Excel (.xlsx)
- ✅ Exportar datos a CSV
- ✅ Gráficas de evolución, variabilidad y distribución clínica
- ✅ Funciona sin internet (modo offline)
- ✅ Datos guardados localmente en el dispositivo

---

XQUENDA v2.0 · Uso médico de apoyo
