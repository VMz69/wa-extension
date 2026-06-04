# 📱 WhatsApp Vertical Mode

> Una extensión de Chrome que transforma WhatsApp Web en una experiencia optimizada para dispositivos móviles con navegación de un único panel

![WhatsApp](https://img.shields.io/badge/WhatsApp-Web-green?style=flat-square&logo=whatsapp)
![Chrome](https://img.shields.io/badge/Chrome-Extension-yellow?style=flat-square&logo=google-chrome)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 🎯 ¿Qué es WhatsApp Vertical Mode?

**WhatsApp Vertical Mode** es una extensión de Chrome que reimagina la interfaz de WhatsApp Web para dispositivos móviles y pantallas pequeñas. 

En lugar de mostrar simultáneamente la lista de chats y el panel de conversación (como lo hace WhatsApp Web por defecto), esta extensión adapta la UI a un **modo de navegación vertical de un solo panel**, permitiendo:

- ✨ **Experiencia móvil mejorada** en navegadores de escritorio
- 🎨 **Interfaz limpia y centrada** en un solo panel a la vez
- 📱 **Navegación intuitiva** entre lista de chats y conversaciones
- ⚡ **Transiciones suaves** entre paneles

---

## 🚀 Características Principales

### 1. **Navegación de Panel Único**
- Los chats se muestran en un panel completo
- Al seleccionar un chat, desliza suavemente al panel de conversación
- Vuelve a la lista de chats con el botón "Atrás" o presionando ESC

### 2. **Botón Flotante Inteligente**
- Botón circular verde con ícono de flecha hacia atrás
- Aparece solo cuando estás viendo una conversación
- Desaparece al regresar a la lista de chats
- Animación de escala al pasar el mouse

### 3. **Responsive Inteligente**
- Se activa automáticamente en pantallas pequeñas (< 768px)
- Se desactiva en pantallas grandes para mantener la experiencia nativa
- Adaptación dinámica al redimensionar la ventana

### 4. **Gestión de Modales y Menús**
- Los diálogos emergentes funcionan correctamente
- Menús contextuales se muestran sin problemas
- Popups de expresiones se posicionan automáticamente

### 5. **Scroll Inteligente**
- Bloquea el scroll cuando sea necesario
- Mantiene la posición correcta entre paneles
- Transiciones suaves sin saltos abruptos

---

## 📦 Instalación

### Requisitos
- Google Chrome (o navegadores basados en Chromium)
- Acceso a WhatsApp Web

### Pasos de Instalación

#### Opción 1: Desde el directorio (Modo Desarrollador)

1. **Descarga la extensión**
   ```bash
   git clone https://github.com/tu-usuario/wa-extension.git
   cd wa-extension
   ```

2. **Abre Chrome** y ve a `chrome://extensions/`

3. **Activa el "Modo de desarrollador"**
   - Busca el toggle en la esquina superior derecha

4. **Carga la extensión sin empaquetar**
   - Haz clic en "Cargar extensión sin empaquetar"
   - Selecciona la carpeta de la extensión

5. **¡Listo!** 🎉
   - Ve a https://web.whatsapp.com
   - La extensión se activará automáticamente

---

## 💡 Cómo Usar

### Navegación Básica

1. **Ver Lista de Chats**
   - Al abrir WhatsApp Web, ves la lista completa de chats
   - Desplázate para ver más conversaciones

2. **Abrir un Chat**
   - Haz clic en cualquier chat de la lista
   - La pantalla desliza suavemente hacia el panel de conversación

3. **Volver a la Lista**
   - Opción A: Haz clic en el **botón verde "Atrás"** (arriba a la derecha)
   - Opción B: Presiona la tecla **ESC**
   - La pantalla desliza de vuelta a la lista de chats

### Atajos de Teclado

| Acción | Atajo |
|--------|-------|
| Volver a lista de chats | `ESC` |
| Cerrar diálogos | `ESC` |

---

## 🔧 Estructura del Proyecto

```
wa-extension/
├── manifest.json       # Configuración de la extensión
├── content.js          # Script principal (inyectado en WhatsApp Web)
├── icon.png           # Ícono de la extensión (128x128px)
└── README.md          # Este archivo
```

### Archivos Clave

- **manifest.json** - Define la versión de la extensión, permisos y scripts
- **content.js** - Script que modifica el DOM y añade interactividad

---

## 🛠️ Detalles Técnicos

### Tecnologías Utilizadas
- **Vanilla JavaScript** - Sin dependencias externas
- **Chrome Extensions API v3** - Compatible con Manifest V3
- **CSS Flexbox** - Para el layout adaptable
- **DOM Manipulation** - Para modificar la UI de WhatsApp

### Cómo Funciona

1. El script se inyecta en `https://web.whatsapp.com/*`
2. Modifica el contenedor principal (`#app`) a un layout flexbox
3. Expande el ancho al 200% (dos paneles lado a lado)
4. Controla el scroll horizontal entre paneles
5. Agrega el botón flotante para navegación
6. Se adapta responsivamente según el tamaño de pantalla

### Puntos de Activación

- **Breakpoint**: 768px (modo móvil: < 768px, modo escritorio: ≥ 768px)
- **Espera de renderización**: 3 segundos tras cargar la página
- **Debounce de scroll**: 400ms para transiciones suaves

---

## 🎨 Personalización

### Cambiar Color del Botón
En `content.js`, busca esta línea:
```javascript
backBtn.style.background = "#25D366"; // Verde WhatsApp
```
Cambia el código hexadecimal al color que prefieras.

### Ajustar la Velocidad de Transición
En `content.js`, busca:
```javascript
backBtn.style.transition = "transform 0.15s ease, box-shadow 0.15s ease";
```
Modifica los valores de tiempo (en segundos).

### Cambiar el Breakpoint Responsivo
En `content.js`, busca:
```javascript
const BREAKPOINT = 768; // Ajusta este valor en píxeles
```

---

## 🐛 Solución de Problemas

### La extensión no se activa
- Asegúrate de estar en https://web.whatsapp.com (exactamente)
- Espera 3-5 segundos a que cargue WhatsApp completamente
- Abre la consola (F12) para revisar errores

### El scroll no se comporta correctamente
- Actualiza la página (Ctrl+R o Cmd+R)
- Limpia el almacén local del navegador

### El botón "Atrás" no aparece
- Asegúrate de que el Zoom del navegador es 100%
- Prueba en modo incógnito para descartar conflictos

### No funciona en pantallas grandes
- Es normal: la extensión solo se activa en pantallas < 768px
- Redimensiona la ventana o usa DevTools para simular móvil

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Si encuentras un bug o tienes una idea:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/MiFeature`)
3. Commit tus cambios (`git commit -am 'Agrega MiFeature'`)
4. Push a la rama (`git push origin feature/MiFeature`)
5. Abre un Pull Request

---

## 📝 Notas de Desarrollo

- **Compatibilidad**: Chrome 88+ (Manifest V3)
- **Performance**: Optimizado para minimizar reflows y repaints
- **Seguridad**: No recopila ni almacena datos del usuario
- **Privacidad**: El script se ejecuta completamente en el navegador

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver el archivo LICENSE para más detalles.

---

## 👨‍💻 Autor

Creado con ❤️ para mejorar tu experiencia en WhatsApp Web

---

## 🙏 Agradecimientos

- WhatsApp por web.whatsapp.com
- Google por la plataforma de extensiones de Chrome
- La comunidad de desarrolladores

---

<div align="center">

**¿Te gusta el proyecto?** Déjale una ⭐ en GitHub

[Reportar un Bug](../../issues) • [Solicitar Feature](../../issues) • [Contactar](mailto:tu-email@ejemplo.com)

</div>
