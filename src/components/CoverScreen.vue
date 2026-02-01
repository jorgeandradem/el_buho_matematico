<script setup>
import { Power, ArrowRight } from 'lucide-vue-next';
import OwlImage from './OwlImage.vue';

// Definimos el evento 'start' para avisar a App.vue cuando entrar
const emit = defineEmits(['start']);

// Función para recargar la página
const reloadApp = () => {
  if(confirm('¿Seguro que quieres recargar?')) {
    location.reload();
  }
};
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-indigo-500 to-purple-600 flex flex-col items-center justify-center p-8 text-white relative animate-fade-in">
    
    <!-- Header: Perfil -->
    <div class="absolute top-6 left-6 flex items-center gap-3 z-50">
        <div class="w-12 h-12 rounded-full bg-white flex items-center justify-center text-indigo-900 text-lg font-bold shadow-lg border-2 border-indigo-200 overflow-hidden">
            <OwlImage customClass="w-full h-full object-cover" />
        </div>
        <div class="block">
            <h3 class="font-bold text-white text-sm md:text-base leading-tight">Jorge Andrade</h3>
            <p class="text-xs md:text-sm text-indigo-100 font-medium">Mentor Digital & IA</p>
        </div>
    </div>
    
    <!-- Header: Botón Salir -->
    <button 
        @click="reloadApp"
        class="absolute top-6 right-6 p-2 rounded-full border-2 border-white/30 text-white hover:bg-white/10 transition-all active:scale-95 group"
        title="Recargar Aplicación"
    >
        <Power :size="24" class="group-hover:text-red-300 transition-colors" />
    </button>

    <!-- Centro: Título y Búho -->
    <div class="bg-white/10 backdrop-blur-md p-12 rounded-3xl shadow-2xl flex flex-col items-center border border-white/20 max-w-xl w-full text-center relative mt-20 z-10">
      <div class="bg-white rounded-full p-6 shadow-xl mb-6 transform hover:scale-110 transition-transform duration-500">
        <OwlImage customClass="w-24 h-24 object-contain" />
      </div>
      
      <h1 class="text-5xl md:text-6xl font-black tracking-tight mb-2 drop-shadow-sm text-white text-center font-numbers">
        Búho Matemático
      </h1>
      <p class="text-xl md:text-2xl font-light text-indigo-100 mb-10 text-center font-handwriting">
        Tu compañero experto en números
      </p>
      
      <!-- Botón de Acción -->
      <button
        @click="emit('start')"
        class="group relative px-8 py-4 bg-white hover:bg-indigo-50 text-indigo-900 rounded-2xl font-black text-xl shadow-xl hover:shadow-2xl transition-all active:scale-95 flex items-center gap-3 overflow-hidden font-sans"
      >
        <span class="relative z-10">Entrar a la Escuela</span>
        <ArrowRight class="relative z-10 group-hover:translate-x-1 transition-transform" />
      </button>
      
      <div class="mt-8 flex flex-col items-center gap-1 z-20 relative text-white">
        <p class="text-sm font-bold text-indigo-100">v2.0 Vue Edition</p>
        <p class="text-sm font-bold text-white drop-shadow-md">© Copyright 2026</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in {
  animation: fadeIn 0.5s ease-out forwards;
}
</style>