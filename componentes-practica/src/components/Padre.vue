<template>
  <div class="padre-container">
    <h2>📡 Estación Meteorológica Principal</h2>
    <p class="info">{{ ubicacion }}</p>
    
    <div class="datos-principales">
      <div class="dato-item">
        <span class="icono">🌡️</span>
        <span class="valor">{{ temperatura }}°C</span>
        <span class="label">Temperatura</span>
      </div>
      <div class="dato-item">
        <span class="icono">💧</span>
        <span class="valor">{{ humedad }}%</span>
        <span class="label">Humedad</span>
      </div>
      <div class="dato-item">
        <span class="icono">🌬️</span>
        <span class="valor">{{ viento }} km/h</span>
        <span class="label">Viento</span>
      </div>
    </div>
    
    <!-- Mostrar mensaje de actualización del hijo con v-if -->
    <div v-if="mensajeActualizacion" class="respuesta-hijo">
      <strong>⚡ Actualización recibida:</strong>
      <p>{{ mensajeActualizacion }}</p>
    </div>
    
    <!-- Componente Hijo con props y listener de evento -->
    <Hijo 
      :datosClima="datosClimaProp" 
      @solicitudActualizacion="manejarSolicitudActualizacion"
    />
  </div>
</template>

<script>
import Hijo from './Hijo.vue';

export default {
  name: 'Padre',
  components: {
    Hijo
  },
  data() {
    return {
      ubicacion: 'Reserva Nacional Huilo-Huilo, Región de Los Ríos',
      temperatura: 12,
      humedad: 85,
      viento: 15,
      datosClimaProp: {
        condicion: 'Parcialmente nublado',
        precipitacion: '45 mm',
        visibilidad: '8 km',
        ultimaActualizacion: new Date().toLocaleTimeString('es-CL')
      },
      mensajeActualizacion: ''
    }
  },
  methods: {
    manejarSolicitudActualizacion(mensaje) {
      this.mensajeActualizacion = mensaje;
      // Simular actualización de datos
      this.temperatura = (Math.random() * 10 + 8).toFixed(1);
      this.humedad = Math.floor(Math.random() * 20 + 70);
      this.viento = Math.floor(Math.random() * 15 + 10);
      this.datosClimaProp.ultimaActualizacion = new Date().toLocaleTimeString('es-CL');
      console.log('📩 Evento recibido del Hijo:', mensaje);
      console.log('🔄 Datos meteorológicos actualizados');
    }
  },
  // Hooks del ciclo de vida
  mounted() {
    console.log('🟢 [MOUNTED] Estación Meteorológica montada en el DOM');
    console.log('📍 Ubicación:', this.ubicacion);
    console.log('🌡️ Temperatura inicial:', this.temperatura + '°C');
  },
  updated() {
    console.log('🔄 [UPDATED] Datos meteorológicos actualizados');
    console.log('⏰ Hora de actualización:', this.datosClimaProp.ultimaActualizacion);
  },
  beforeUnmount() {
    console.log('🔴 [BEFORE UNMOUNT] Cerrando Estación Meteorológica');
  }
}
</script>

<style scoped>
.padre-container {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: 3px solid #5a67d8;
  border-radius: 15px;
  padding: 25px;
  margin: 20px;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
  color: white;
}

h2 {
  color: #fff;
  margin-top: 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.info {
  background-color: rgba(255, 255, 255, 0.2);
  padding: 10px;
  border-radius: 5px;
  border-left: 4px solid #ffd700;
  color: #fff;
  font-weight: 500;
  margin-bottom: 20px;
}

.datos-principales {
  display: flex;
  justify-content: space-around;
  margin: 20px 0;
  flex-wrap: wrap;
}

.dato-item {
  background-color: rgba(255, 255, 255, 0.95);
  border-radius: 10px;
  padding: 20px;
  text-align: center;
  min-width: 120px;
  margin: 10px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
  transition: transform 0.3s;
}

.dato-item:hover {
  transform: translateY(-5px);
}

.dato-item .icono {
  font-size: 32px;
  display: block;
  margin-bottom: 10px;
}

.dato-item .valor {
  display: block;
  font-size: 24px;
  font-weight: bold;
  color: #333;
  margin-bottom: 5px;
}

.dato-item .label {
  display: block;
  font-size: 14px;
  color: #666;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.respuesta-hijo {
  background-color: rgba(255, 255, 255, 0.95);
  border: 2px solid #ffd700;
  border-radius: 8px;
  padding: 15px;
  margin: 15px 0;
  animation: fadeIn 0.5s;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

.respuesta-hijo strong {
  color: #f57c00;
  display: block;
  margin-bottom: 8px;
}

.respuesta-hijo p {
  margin: 0;
  color: #333;
  font-size: 16px;
}
</style>
