<template>
  <div id="app">
    <h1>�️ Estación Meteorológica Huilo-Huilo</h1>
    <p class="subtitle">Reserva Nacional Huilo-Huilo - Región de Los Ríos, Chile</p>
    <p class="descripcion">Sistema de monitoreo climático en tiempo real</p>
    
    <!-- Componente Padre (EstacionPrincipal que contiene DetallesClima) -->
    <Padre />
    
    <div class="instrucciones">
      <h3>📋 Componentes Implementados:</h3>
      <ol>
        <li>El componente padre pasa datos meteorológicos al hijo mediante <code>props</code></li>
        <li>El hijo puede solicitar actualización de datos emitiendo eventos con <code>$emit</code></li>
        <li>Los hooks del ciclo de vida registran eventos en la consola (F12)</li>
      </ol>
    </div>
  </div>
</template>

<script>
import Padre from './components/Padre.vue'

export default {
  name: 'App',
  components: {
    Padre
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
}

h1 {
  color: #2196f3;
  text-align: center;
  margin-bottom: 10px;
}

.subtitle {
  text-align: center;
  color: #555;
  font-size: 18px;
  margin: 5px 0;
  font-weight: 600;
}

.descripcion {
  text-align: center;
  color: #777;
  font-size: 14px;
  margin-bottom: 30px;
  font-style: italic;
}

.instrucciones {
  background-color: #f9f9f9;
  border: 2px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  margin-top: 30px;
}

.instrucciones h3 {
  color: #42b983;
  margin-top: 0;
}

.instrucciones ol {
  text-align: left;
  line-height: 1.8;
}

.instrucciones code {
  background-color: #e3f2fd;
  padding: 2px 6px;
  border-radius: 3px;
  color: #1976d2;
  font-family: 'Courier New', monospace;
}
</style>
