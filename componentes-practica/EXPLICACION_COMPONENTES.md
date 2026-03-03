# Explicación del Proyecto: Componentes en Vue.js

**Estudiante:** Alicia Piero  
**Módulo:** 7 - Desarrollo de Aplicaciones Web con Vue.js  
**Fecha:** 25 de febrero de 2026  
**Proyecto:** componentes-practica  

---

## 1. ¿Cómo se pasan los datos con Props?

### Concepto

Los **props** (propiedades) son el mecanismo de Vue.js para pasar datos desde un componente padre hacia un componente hijo. Los props permiten la comunicación unidireccional de datos de arriba hacia abajo en la jerarquía de componentes.

### Implementación en el Proyecto

En nuestro proyecto, el componente **Padre.vue** pasa un mensaje al componente **Hijo.vue** utilizando props:

**En el componente Padre.vue:**
```vue
<template>
  <Hijo 
    :mensajeDelPadre="mensajeParaHijo" 
    @respuestaHijo="manejarRespuestaHijo"
  />
</template>

<script>
data() {
  return {
    mensajeParaHijo: 'Hola desde el componente padre'
  }
}
</script>
```

**En el componente Hijo.vue:**
```vue
<script>
export default {
  name: 'Hijo',
  props: {
    mensajeDelPadre: {
      type: String,
      required: true
    }
  }
}
</script>
```

### Proceso

1. **Declaración:** El componente hijo declara qué props espera recibir en la sección `props`, especificando el tipo de dato y si es requerido.

2. **Vinculación (Binding):** El componente padre usa la sintaxis `:nombreProp="valor"` (v-bind) para pasar datos al hijo. Los dos puntos (`:`) indican que estamos vinculando una expresión JavaScript, no un string literal.

3. **Uso:** El componente hijo puede usar el prop directamente en su template como `{{ mensajeDelPadre }}` o en su lógica de script como `this.mensajeDelPadre`.

### Características importantes:

- **Flujo unidireccional:** Los datos fluyen solo del padre al hijo, nunca al revés.
- **Inmutabilidad:** El componente hijo NO debe modificar directamente un prop recibido.
- **Reactividad:** Si el dato en el padre cambia, el prop en el hijo se actualiza automáticamente.
- **Validación:** Se puede especificar el tipo de dato, si es requerido, valores por defecto, etc.

---

## 2. ¿Cómo se emiten eventos con $emit?

### Concepto

Mientras que los props permiten la comunicación de padre a hijo, **$emit** es el mecanismo de Vue.js para que un componente hijo se comunique con su componente padre. El hijo emite un evento personalizado y el padre puede escucharlo y responder.

### Implementación en el Proyecto

**En el componente Hijo.vue (emisor del evento):**
```vue
<template>
  <button @click="enviarRespuesta">
    Enviar respuesta al Padre
  </button>
</template>

<script>
methods: {
  enviarRespuesta() {
    this.$emit('respuestaHijo', '¡Hola Padre! Mensaje recibido desde el componente Hijo 👋');
  }
}
</script>
```

**En el componente Padre.vue (receptor del evento):**
```vue
<template>
  <Hijo 
    :mensajeDelPadre="mensajeParaHijo" 
    @respuestaHijo="manejarRespuestaHijo"
  />
</template>

<script>
methods: {
  manejarRespuestaHijo(mensaje) {
    this.respuestaDelHijo = mensaje;
    console.log('Evento recibido del Hijo:', mensaje);
  }
}
</script>
```

### Proceso

1. **Emisión:** El hijo llama a `this.$emit('nombreEvento', datos)` para emitir un evento personalizado. El primer argumento es el nombre del evento y los siguientes son los datos que se quieren enviar.

2. **Escucha:** El padre usa la sintaxis `@nombreEvento="metodo"` (v-on) en el template donde incluye el componente hijo para escuchar ese evento.

3. **Manejo:** Cuando el evento se dispara, se ejecuta el método especificado en el padre, que recibe los datos enviados como argumentos.

### Características importantes:

- **Comunicación hacia arriba:** Los eventos permiten que los hijos notifiquen a los padres sobre acciones o cambios.
- **Desacoplamiento:** El hijo no necesita conocer la implementación del padre, solo emite eventos.
- **Datos opcionales:** Se pueden enviar múltiples argumentos con el evento.
- **Nomenclatura:** Por convención, los nombres de eventos se escriben en kebab-case (palabras-separadas-por-guiones).

---

## 3. ¿Qué hace cada Hook del Ciclo de Vida utilizado?

### Concepto

Los **hooks del ciclo de vida** son métodos especiales que Vue.js ejecuta automáticamente en diferentes momentos desde la creación hasta la destrucción de un componente. Permiten ejecutar código en momentos específicos del ciclo de vida del componente.

### Hooks Implementados

En nuestro componente **Padre.vue** implementamos tres hooks importantes:

#### 1. mounted()

```javascript
mounted() {
  console.log('🟢 [MOUNTED] El componente Padre ha sido montado en el DOM');
}
```

**¿Cuándo se ejecuta?**  
Se ejecuta inmediatamente después de que el componente ha sido montado en el DOM (Document Object Model).

**¿Para qué se usa?**  
- Realizar peticiones HTTP/AJAX para obtener datos de APIs.
- Acceder y manipular elementos del DOM directamente.
- Inicializar librerías de terceros que requieren que el DOM esté presente.
- Configurar event listeners o temporizadores.

**En nuestro proyecto:**  
Se ejecuta cuando el componente Padre (y su hijo) se cargan por primera vez en la página, confirmando que todo está listo para interactuar.

---

#### 2. updated()

```javascript
updated() {
  console.log('🔄 [UPDATED] El componente Padre se ha actualizado');
}
```

**¿Cuándo se ejecuta?**  
Se ejecuta después de que los datos del componente han cambiado y el DOM ha sido re-renderizado para reflejar esos cambios.

**¿Para qué se usa?**  
- Reaccionar a cambios en los datos después de que el DOM se ha actualizado.
- Realizar operaciones que dependen del DOM actualizado.
- Sincronizar el componente con algún recurso externo cuando los datos cambian.

**Precaución:**  
NUNCA modificar datos reactivos (del `data()`) dentro de `updated()` directamente, ya que esto causaría un bucle infinito de actualizaciones.

**En nuestro proyecto:**  
Se ejecuta cuando el usuario hace clic en el botón del componente Hijo, ya que esto actualiza la variable `respuestaDelHijo` en el componente Padre, provocando una re-renderización.

---

#### 3. beforeUnmount()

```javascript
beforeUnmount() {
  console.log('🔴 [BEFORE UNMOUNT] El componente Padre está a punto de ser destruido');
}
```

**¿Cuándo se ejecuta?**  
Se ejecuta justo antes de que el componente sea destruido y removido del DOM. El componente aún es completamente funcional en este punto.

**¿Para qué se usa?**  
- Limpiar temporizadores (clearInterval, clearTimeout).
- Cancelar peticiones HTTP pendientes.
- Remover event listeners manualmente añadidos.
- Cerrar conexiones (WebSockets, etc.).
- Realizar tareas de limpieza antes de que el componente desaparezca.

**En nuestro proyecto:**  
Se ejecutaría si navegáramos a otra página o ruta de la aplicación que no incluya el componente Padre, permitiéndonos hacer limpieza de recursos antes de que el componente sea eliminado.

---

## Flujo del Ciclo de Vida Completo

```
Creación:
  beforeCreate  → El componente está inicializándose
  created       → El componente está creado (data y methods disponibles)

Montaje:
  beforeMount   → Justo antes de insertar el componente en el DOM
  mounted       → ✅ El componente está en el DOM (usado en nuestro proyecto)

Actualización:
  beforeUpdate  → Antes de que el DOM se actualice por cambios en los datos
  updated       → ✅ El DOM se ha actualizado (usado en nuestro proyecto)

Desmontaje:
  beforeUnmount → ✅ Antes de destruir el componente (usado en nuestro proyecto)
  unmounted     → El componente ha sido destruido
```

---

## Conclusión

Este proyecto demuestra los conceptos fundamentales de Vue.js:

1. **Props:** Permiten la comunicación de padre a hijo (flujo descendente de datos).
2. **Eventos ($emit):** Permiten la comunicación de hijo a padre (flujo ascendente de eventos).
3. **Hooks del Ciclo de Vida:** Permiten ejecutar código en momentos específicos de la vida del componente.

Juntos, estos mecanismos crean una arquitectura de componentes robusta, mantenible y reactiva que es la base del desarrollo moderno con Vue.js.

---

**Nota:** Para ver los mensajes de los hooks del ciclo de vida, abrir la consola del navegador (F12) y observar los mensajes que aparecen cuando:
- La página carga (mounted)
- Se hace clic en el botón del hijo (updated)
- Se navega fuera de la aplicación (beforeUnmount)
