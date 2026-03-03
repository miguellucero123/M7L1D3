<template>
  <div class="hijo-container">
    <h3>🌤️ Detalles Meteorológicos</h3>
    
    <div class="detalles-clima">
      <div class="detalle-row">
        <span class="label-detalle">☁️ Condición:</span>
        <span class="valor-detalle">{{ datosClima.condicion }}</span>
      </div>
      <div class="detalle-row">
        <span class="label-detalle">🌧️ Precipitación:</span>
        <span class="valor-detalle">{{ datosClima.precipitacion }}</span>
      </div>
      <div class="detalle-row">
        <span class="label-detalle">👁️ Visibilidad:</span>
        <span class="valor-detalle">{{ datosClima.visibilidad }}</span>
      </div>
      <div class="detalle-row">
        <span class="label-detalle">⏰ Última actualización:</span>
        <span class="valor-detalle">{{ datosClima.ultimaActualizacion }}</span>
      </div>
    </div>
    
    <button @click="solicitarActualizacion" class="btn-respuesta">
      🔄 Solicitar Actualización de Datos
    </button>
  </div>
</template>

<script>
export default {
  name: 'Hijo',
  props: {
    datosClima: {
      type: Object,
      required: true
    }
  },
  methods: {
    solicitarActualizacion() {
      const mensaje = `Solicitud de actualización enviada a las ${new Date().toLocaleTimeString('es-CL')}`;
      this.$emit('solicitudActualizacion', mensaje);
      console.log('📤 Emitiendo evento: solicitudActualizacion');
      console.log('📊 Datos climáticos actuales:', this.datosClima);
    }
  }
}
</script>

<style scoped>
.hijo-container {
  background-color: rgba(255, 255, 255, 0.95);
  border: 2px solid #4fc3f7;
  border-radius: 12px;
  padding: 20px;
  margin: 20px 0;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

h3 {
  color: #0277bd;
  margin-top: 0;
  border-bottom: 2px solid #4fc3f7;
  padding-bottom: 10px;
}

.detalles-clima {
  margin: 15px 0;
}

.detalle-row {
  display: flex;
  justify-content: space-between;
  padding: 12px;
  margin: 8px 0;
  background-color: #f5f5f5;
  border-radius: 6px;
  transition: background-color 0.3s;
}

.detalle-row:hover {
  background-color: #e3f2fd;
}

.label-detalle {
  font-weight: 600;
  color: #555;
}

.valor-detalle {
  font-weight: bold;
  color: #0277bd;
}

.btn-respuesta {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 14px 28px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 600;
  margin-top: 15px;
  transition: all 0.3s;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
  width: 100%;
}

.btn-respuesta:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
}

.btn-respuesta:active {
  transform: translateY(0);
}
</style>
