<script setup>
import { ref } from 'vue';
import { Plus, Minus, X as MultiplyIcon, Divide } from 'lucide-vue-next';

// Importamos los componentes
import CoverScreen from './components/CoverScreen.vue';
import IndexScreen from './components/IndexScreen.vue';
import GenericTableModule from './components/GenericTableModule.vue';
import DivisionModule from './components/DivisionModule.vue';

// Estado de navegación
const currentView = ref('cover'); 
const previousView = ref(null); 

const navigateTo = (viewName) => {
  previousView.value = currentView.value; 
  currentView.value = viewName;
};
</script>

<template>
  <div class="antialiased text-slate-900 font-sans">
    
    <!-- 1. PORTADA -->
    <CoverScreen 
      v-if="currentView === 'cover'" 
      @start="navigateTo('index')" 
    />

    <!-- 2. MENÚ PRINCIPAL -->
    <IndexScreen 
      v-if="currentView === 'index'"
      :fromView="previousView"
      @select="(option) => navigateTo(option)"
      @exit="navigateTo('cover')"
    />

    <!-- 3. MÓDULOS DE EJERCICIOS -->
    
    <!-- SUMAR (Bloque explícito) -->
    <GenericTableModule 
      v-if="currentView === 'add'"
      key="module-add" 
      operation="add"
      title="Tablas de Sumar"
      colorTheme="green"
      :icon="Plus"
      @back="navigateTo('index')"
    />

    <!-- RESTAR (Bloque explícito) -->
    <GenericTableModule 
      v-if="currentView === 'sub'"
      key="module-sub"
      operation="sub"
      title="Tablas de Restar"
      colorTheme="orange"
      :icon="Minus"
      @back="navigateTo('index')"
    />

    <!-- MULTIPLICAR (Bloque explícito) -->
    <GenericTableModule 
      v-if="currentView === 'mult'"
      key="module-mult"
      operation="mult"
      title="Tablas de Multiplicar"
      colorTheme="purple"
      :icon="MultiplyIcon"
      @back="navigateTo('index')"
    />

    <!-- DIVIDIR (Módulo especial) -->
    <DivisionModule 
      v-if="currentView === 'div'"
      key="module-div"
      @back="navigateTo('index')"
    />

  </div>
</template>

<style>
/* Estilos globales */
.font-handwriting { font-family: 'Patrick Hand', cursive; }
.font-numbers { font-family: 'Nunito', sans-serif; font-weight: 800; }
body { background-color: #f0f4f8; }
</style>