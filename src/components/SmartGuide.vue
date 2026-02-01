<script setup>
defineProps({
  currentAdvice: {
    type: String,
    required: true
  }
});
</script>

<template>
  <!-- TRUCO MAESTRO: v-if="currentAdvice" 
       Si no hay consejo, este div NO EXISTE. Adiós recuadro fantasma. -->
  <div 
    v-if="currentAdvice" 
    class="w-full max-w-lg mx-auto transition-all duration-300 animate-fade-in"
  >
    <div class="bg-blue-900 rounded-2xl p-3 sm:p-4 shadow-xl flex items-center gap-3 border-2 border-blue-800">
      
      <!-- Avatar Búho -->
      <div class="relative flex-shrink-0">
        <div class="w-12 h-12 sm:w-16 sm:h-16 bg-white rounded-full flex items-center justify-center border-4 border-yellow-400 shadow-md">
           <span class="text-2xl sm:text-4xl">🦉</span>
        </div>
      </div>

      <!-- Texto Consejo -->
      <div class="flex-1 min-w-0">
        <h4 class="text-yellow-400 text-[10px] sm:text-xs font-extrabold uppercase tracking-widest mb-0.5">
          Profesor Búho:
        </h4>
        <p class="text-white font-bold leading-tight text-sm sm:text-lg">
          {{ currentAdvice }}
        </p>
      </div>

    </div>
  </div>
</template>

<style scoped>
.animate-fade-in { animation: fadeIn 0.3s ease-out; }
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-5px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>