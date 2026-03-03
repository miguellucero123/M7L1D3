# 🌦️ Proyecto: Estación Meteorológica Huilo-Huilo

Este proyecto demuestra el uso de componentes en Vue.js con props, eventos y hooks del ciclo de vida, aplicado a una estación meteorológica de la Reserva Nacional Huilo-Huilo, Región de Los Ríos, Chile.

---

## 🚀 Cómo ejecutar el proyecto

### 1. Instalar dependencias (primera vez)

```bash
npm install
```

### 2. Ejecutar el servidor de desarrollo

```bash
npm run serve
```

El proyecto estará disponible en: **http://localhost:8080**

---

## 📂 Estructura del Proyecto

```
componentes-practica/
├── src/
│   ├── App.vue              # Componente raíz - Estación Meteorológica
│   ├── components/
│   │   ├── Padre.vue        # Estación Principal (Padre)
│   │   └── Hijo.vue         # Detalles Climáticos (Hijo)
│   ├── assets/              # Recursos estáticos
│   └── main.js              # Punto de entrada
├── public/
│   └── index.html
├── package.json
└── README.md
```

---

## 🎯 Jerarquía de Componentes

```
App.vue (Estación Meteorológica)
  └── Padre.vue (Estación Principal)
        └── Hijo.vue (Detalles Climáticos)
```

---

## ✅ Funcionalidades Implementadas

### 1. **Props** (Padre → Hijo)
- El componente Padre (Estación Principal) pasa datos meteorológicos al componente Hijo
- El Hijo recibe los datos climáticos mediante props (objeto con condición, precipitación, visibilidad, etc.)
- Los datos se muestran en formato de detalles meteorológicos

### 2. **Eventos** (Hijo → Padre)
- El Hijo tiene un botón "Solicitar Actualización de Datos"
- Al hacer clic, emite un evento `solicitudActualizacion`
- El Padre escucha el evento y actualiza los datos meteorológicos (temperatura, humedad, viento)
- Se muestra un mensaje de confirmación usando `v-if`

### 3. **Hooks del Ciclo de Vida** (en Padre.vue)
- **mounted**: Registra la inicialización de la estación meteorológica
- **updated**: Registra cada actualización de datos climáticos
- **beforeUnmount**: Se ejecuta antes de cerrar la estación

---

## 🔍 Cómo Probar

1. **Abrir el navegador** en http://localhost:8080
2. **Observar** los datos meteorológicos iniciales (temperatura, humedad, viento)
3. **Revisar** los detalles climáticos que el Padre pasa al Hijo mediante props
4. **Hacer clic** en el botón "🔄 Solicitar Actualización de Datos"
5. **Ver** cómo se actualizan los valores meteorológicos automáticamente
6. **Abrir la consola** del navegador (F12) para ver los mensajes de los hooks del ciclo de vida:
   - Al cargar la página: mensajes de `mounted` con datos iniciales
   - Al hacer clic en el botón: mensajes de `updated` con la hora de actualización
   - Los eventos de comunicación entre componentes

---

## 📦 Comandos Disponibles

### Instalar dependencias
```bash
npm install
```

### Ejecutar servidor de desarrollo
```bash
npm run serve
```

### Compilar para producción
```bash
npm run build
```

### Linter
```bash
npm run lint
```

---

## 📸 Captura de Pantalla

Para la entrega, incluir una captura de pantalla de la consola del navegador mostrando los mensajes de los hooks del ciclo de vida.

---

## 📄 Documentación Incluida

- **EXPLICACION_COMPONENTES.md**: Documento con explicaciones detalladas sobre:
  - Cómo se pasan los datos con props
  - Cómo se emiten eventos con $emit
  - Qué hace cada hook del ciclo de vida utilizado

---

## 🛠️ Tecnologías Utilizadas

- Vue.js 3.x
- Vue CLI 5.0.9
- JavaScript (ES6+)
- HTML5
- CSS3

---

## 🌲 Sobre la Reserva Nacional Huilo-Huilo

La Reserva Nacional Huilo-Huilo se encuentra en la Región de Los Ríos, Chile. Es conocida por:
- Su clima templado lluvioso con alta precipitación anual
- Bosques nativos de especies como coihue, lenga y araucarias
- Biodiversidad única de la Patagonia chilena
- Temperaturas promedio entre 8°C y 15°C
- Alta humedad ambiental (70-90%)

Este proyecto simula una estación meteorológica que podría implementarse en esta reserva para monitorear las condiciones climáticas en tiempo real.

---

## 📚 Recursos Adicionales

- [Documentación oficial de Vue.js](https://vuejs.org/)
- [Props](https://vuejs.org/guide/components/props.html)
- [Eventos de componentes](https://vuejs.org/guide/components/events.html)
- [Hooks del ciclo de vida](https://vuejs.org/guide/essentials/lifecycle.html)

---

**Fecha de creación:** 25 de febrero de 2026  
**Módulo:** 7 - Framework Vue.js  
**Alumno:** Alicia Piero

---

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
