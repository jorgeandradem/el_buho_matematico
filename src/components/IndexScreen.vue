<script setup>
import { ref, onMounted } from 'vue';
import { 
  Plus, Minus, X as MultiplyIcon, Divide, LogOut, 
  User, Pencil, Check, BookOpen 
} from 'lucide-vue-next';
import OwlImage from './OwlImage.vue';
import { useOnline } from '@vueuse/core';
import { playOwlHoot } from '../utils/sound'; // Importamos el sonido

const emit = defineEmits(['select', 'exit']);
const props = defineProps(['fromView']); // Recibimos de dónde venimos

// Estado
const studentName = ref(localStorage.getItem('owlStudentName') || "");
const isEditingName = ref(!localStorage.getItem('owlStudentName'));
const showOwl = ref(false);
const greeting = ref("");
const isExiting = ref(false);
const isOnline = useOnline();

const options = [
  { id: 'add', label: 'Sumar', icon: Plus, color: 'bg-green-500', desc: 'Aprende a agregar' },
  { id: 'sub', label: 'Restar', icon: Minus, color: 'bg-orange-500', desc: 'Aprende a quitar' },
  { id: 'mult', label: 'Multiplicar', icon: MultiplyIcon, color: 'bg-purple-500', desc: 'Grupos iguales' },
  { id: 'div', label: 'Dividir', icon: Divide, color: 'bg-blue-500', desc: 'Repartir en partes' },
];

// --- TEXT-TO-SPEECH (Voz del navegador) ---
const speak = (text) => {
  if ('speechSynthesis' in window) {
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(text);
    utterance.lang = 'es-ES';
    utterance.pitch = 1.2; // Un poco agudo para parecer amigable
    utterance.rate = 1.0;  // Velocidad normal
    window.speechSynthesis.speak(utterance);
  }
};

onMounted(() => {
  // Animación de entrada
  setTimeout(() => {
    showOwl.value = true;
    
    // LÓGICA DE SALUDO Y SONIDO
    // Solo saludamos si venimos de la portada (cover) o es la primera carga
    if (props.fromView === 'cover' || !props.fromView) {
        playOwlHoot(); // <--- Sonido del Búho al entrar
        
        setTimeout(() => {
            updateGreeting();
            // Leemos el saludo un poco después del hoot
            if (studentName.value) speak(`Hola ${studentName.value}, bienvenido a tu aula.`);
            else speak("Hola, bienvenido. Escribe tu nombre.");
        }, 800); // Esperamos a que termine el sonido del búho
    } else {
        // Si venimos de un módulo (ej: volver de sumar), solo mostramos el texto sin hablar ni piar
        updateGreeting(true); 
    }
  }, 300);
});

const updateGreeting = (silent = false) => {
  if (studentName.value) {
    greeting.value = `¡Hola ${studentName.value}! Bienvenido a tu Aula Virtual.`;
  } else {
    greeting.value = "¡Hola! Bienvenido. Escribe tu nombre abajo.";
  }
};

const saveName = () => {
  if (studentName.value.trim()) {
    localStorage.setItem('owlStudentName', studentName.value);
    isEditingName.value = false;
    const msg = `¡Gracias ${studentName.value}! Ahora a aprender.`;
    greeting.value = msg;
    speak(msg);
  }
};

const handleExit = () => {
  isExiting.value = true;
  const byeMsg = `¡ADIÓS ${studentName.value || 'Amigo'}! ¡Vuelve pronto!`;
  greeting.value = byeMsg;
  
  // SONIDO DE DESPEDIDA
  playOwlHoot(); // <--- Sonido del Búho al salir
  setTimeout(() => speak("Adiós, vuelve pronto"), 500);
  
  setTimeout(() => {
    emit('exit');
  }, 2500);
};
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-indigo-500 to-purple-600 flex flex-col justify-between p-4 overflow-hidden relative">
    
    <!-- Header -->
    <header class="flex flex-col items-center w-full max-w-lg mx-auto pt-2 z-30 mb-2">
      <div class="flex justify-between items-center w-full mb-2">
          <button 
              @click="handleExit" 
              :disabled="isExiting"
              class="p-2 bg-white rounded-full text-indigo-600 hover:scale-110 transition-transform shadow-lg border-2 border-indigo-100 disabled:opacity-50" 
              title="Salir a Pantalla Principal"
          >
              <LogOut :size="20" class="transform rotate-180" />
          </button>
          
          <div class="flex flex-col items-center">
              <div class="bg-white p-2 rounded-full shadow-lg mb-1 -mt-2">
                  <span class="text-2xl font-bold text-indigo-600">π</span>
              </div>
              <h2 class="text-2xl font-black text-white leading-none drop-shadow-md">Materias</h2>
          </div>
          
          <div class="w-10 flex justify-end">
              <div v-if="!isOnline" class="text-white/80 text-xs font-bold bg-white/20 px-2 py-1 rounded">Offline</div>
          </div> 
      </div>
    </header>

    <!-- Zona del Búho -->
    <div class="w-full max-w-lg mx-auto grid grid-cols-2 gap-4 px-0 z-20 mb-2 items-end min-h-[160px]">
       <div class="flex items-center justify-center pb-4">
           <div v-if="showOwl" class="bg-white rounded-2xl p-4 shadow-xl border-2 border-indigo-200 relative animate-fade-in w-full text-center">
              <p class="text-indigo-950 font-extrabold font-sans text-base leading-snug tracking-wide">
                  {{ greeting }}
              </p>
              <div class="absolute top-1/2 -right-3 w-4 h-4 bg-white transform rotate-45 border-t-2 border-r-2 border-indigo-200 mt-[-8px]"></div>
           </div>
       </div>

       <div class="flex flex-col items-center justify-end relative">
           <div v-if="showOwl" class="w-24 h-24 filter drop-shadow-lg transform -rotate-12 mb-2 transition-all duration-1000" :class="{ 'opacity-50 scale-75': isExiting }">
              <OwlImage customClass="w-full h-full object-contain" />
           </div>
           
           <div class="bg-white/20 backdrop-blur-sm p-1.5 rounded-full flex items-center gap-2 border border-white/30 shadow-sm w-full justify-between">
              <div class="bg-white p-1 rounded-full shrink-0">
                  <User :size="16" class="text-indigo-600" />
              </div>
              
              <div v-if="isEditingName" class="flex items-center gap-1 flex-1 min-w-0">
                  <input 
                      type="text" 
                      v-model="studentName"
                      @keyup.enter="saveName"
                      placeholder="Nombre..."
                      class="bg-transparent text-white placeholder-indigo-200 font-bold text-sm outline-none w-full px-1"
                      autoFocus
                  />
                  <button @click="saveName" class="bg-green-400 p-1 rounded-full text-green-900 hover:bg-green-300 shrink-0">
                      <Check :size="14" />
                  </button>
              </div>
              
              <div v-else class="flex items-center justify-center gap-2 px-2 cursor-pointer w-full" @click="isEditingName = true" title="Clic para editar">
                  <span class="text-white font-bold text-sm truncate">{{ studentName || "Estudiante" }}</span>
                  <Pencil :size="12" class="text-indigo-200 shrink-0" />
              </div>
          </div>
       </div>
    </div>

    <!-- Rejilla de Botones -->
    <div class="grid grid-cols-2 gap-4 w-full max-w-lg mx-auto flex-1 content-start py-2 z-10">
      <button
        v-for="opt in options"
        :key="opt.id"
        @click="emit('select', opt.id)"
        class="group bg-white p-4 rounded-xl border-4 border-white hover:border-indigo-200 shadow-md transition-all active:scale-95 flex flex-col items-center justify-center gap-2 h-full min-h-[140px]"
      >
        <div :class="`w-14 h-14 rounded-full ${opt.color} flex items-center justify-center shadow-md group-hover:scale-110 transition-transform`">
          <component :is="opt.icon" :size="28" class="text-white" :stroke-width="3" />
        </div>
        <div class="text-center">
          <h3 class="text-xl font-black text-slate-900 leading-tight">{{ opt.label }}</h3>
          <p class="text-slate-900 font-bold text-sm mt-1">{{ opt.desc }}</p>
        </div>
      </button>
    </div>

    <!-- Pie -->
    <div class="bg-indigo-50 rounded-xl border-2 border-indigo-100 p-3 flex items-center gap-3 shadow-md w-full max-w-lg mx-auto mb-2 z-10 mt-4">
      <BookOpen class="text-indigo-600 flex-shrink-0" :size="24" />
      <p class="text-slate-900 text-xs font-bold leading-snug">
        Practica 10 minutos al día para ser un experto.
      </p>
    </div>
  </div>
</template>

<style scoped>
.animate-fade-in {
  animation: fadeIn 0.5s ease-out forwards;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>