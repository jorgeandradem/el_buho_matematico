<script setup>
import { ref, onMounted, computed, watch, nextTick } from 'vue';
import { 
  ArrowLeft, RefreshCw, Trophy, Eraser, Eye, EyeOff, Check,
  ListOrdered, Book, HelpCircle 
} from 'lucide-vue-next';
import SimpleConfetti from './SimpleConfetti.vue';
import VerticalExercise from './VerticalExercise.vue';

const props = defineProps({
  operation: String, 
  title: String,
  colorTheme: String,
  icon: Object
});

const emit = defineEmits(['back']);

// ESTADO GENERAL
const isNotebookMode = ref(true); 
const selectedNumber = ref('random');
const difficulty = ref(1); // 1 = 1 cifra, 2 = 2 cifras
const showConfetti = ref(false);
const isSuccess = ref(false);
const refreshKey = ref(0); 

// ESTADO MODO RÁPIDO
const userInputs = ref({});
const showTable = ref(false);
const exercises = ref([]);
const quickInputRefs = ref({}); 
const activeInputId = ref(null); 

const themes = {
  blue: { bg: 'bg-blue-50', text: 'text-blue-900', border: 'border-blue-200', btn: 'bg-blue-600 hover:bg-blue-700', light: 'bg-blue-100', textLight: 'text-blue-600' },
  green: { bg: 'bg-green-50', text: 'text-green-900', border: 'border-green-200', btn: 'bg-green-600 hover:bg-green-700', light: 'bg-green-100', textLight: 'text-green-600' },
  purple: { bg: 'bg-purple-50', text: 'text-purple-900', border: 'border-purple-200', btn: 'bg-purple-600 hover:bg-purple-700', light: 'bg-purple-100', textLight: 'text-purple-600' },
  orange: { bg: 'bg-orange-50', text: 'text-orange-900', border: 'border-orange-200', btn: 'bg-orange-600 hover:bg-orange-700', light: 'bg-orange-100', textLight: 'text-orange-600' },
};
const themeClasses = computed(() => themes[props.colorTheme] || themes.blue);

const generateExercises = async () => {
  isSuccess.value = false;
  showConfetti.value = false;
  userInputs.value = {};
  activeInputId.value = null;
  exercises.value = [];
  await nextTick();

  if (!isNotebookMode.value) {
    let baseArray = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    if (selectedNumber.value === 'random') baseArray.sort(() => Math.random() - 0.5);
    exercises.value = baseArray.map(i => createExerciseData(i));
    await nextTick();
    if (exercises.value.length > 0) focusQuickInput(exercises.value[0].id);
  } else {
    // Forzamos regeneración del componente VerticalExercise
    refreshKey.value++; 
  }
};

const createExerciseData = (i) => {
    let left = 0, right = 0, opChar = '+', result = 0;
    let currentTableNum = selectedNumber.value === 'random' ? Math.floor(Math.random() * 9) + 2 : parseInt(selectedNumber.value);
    let varNum = (typeof i === 'number' && i <= 10) ? i : Math.floor(Math.random() * 9) + 2;

    if (props.operation === 'sub') {
        left = Math.max(currentTableNum, varNum) + Math.min(currentTableNum, varNum); 
        right = Math.min(currentTableNum, varNum); 
        opChar = '-';
        result = left - right;
    } else if (props.operation === 'add') {
        left = currentTableNum; 
        right = varNum; 
        opChar = '+';
        result = left + right;
    } else { 
        left = currentTableNum; 
        right = varNum; 
        opChar = 'x';
        result = left * right;
    }

    return { 
        id: `ex-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`, 
        left, right, operator: opChar, result 
    };
};

onMounted(() => { setTimeout(generateExercises, 100); });
// Observamos cambios en dificultad para regenerar inmediatamente
watch([selectedNumber, difficulty, isNotebookMode], generateExercises);

const setQuickRef = (id, el) => { if (el) quickInputRefs.value[id] = el; };
const focusQuickInput = (id) => {
    activeInputId.value = id;
    nextTick(() => { const el = quickInputRefs.value[id]; if (el) el.focus(); });
};
const handleInput = async (id, value) => {
  if (!/^\d*$/.test(value)) return;
  if (isSuccess.value) return;
  userInputs.value[id] = value;
  const currentEx = exercises.value.find(e => e.id === id);
  if (!currentEx) return;
  if (parseInt(value) === currentEx.result) {
      const idx = exercises.value.findIndex(e => e.id === id);
      if (idx < exercises.value.length - 1) focusQuickInput(exercises.value[idx + 1].id);
      else { activeInputId.value = null; isSuccess.value = true; showConfetti.value = true; }
  }
};
</script>

<template>
  <div :class="`min-h-screen ${themeClasses.bg} font-sans p-4 pb-32 md:p-8 flex flex-col transition-colors duration-500`">
    <SimpleConfetti :isActive="showConfetti" />
    
    <div class="max-w-4xl mx-auto w-full mb-4 flex flex-col md:flex-row justify-between items-center gap-4">
      <div class="flex items-center gap-4 w-full md:w-auto">
        <button @click="emit('back')" class="text-slate-500 hover:text-slate-800 transition-colors flex items-center gap-2 font-bold">
          <ArrowLeft :size="24" /> Volver
        </button>
        <h1 class="text-xl md:text-3xl font-extrabold text-slate-800 flex items-center gap-2">
          <span :class="`${themeClasses.btn} text-white p-2 rounded-lg`">
            <component :is="icon" :size="20" />
          </span>
          {{ title }}
        </h1>
      </div>

      <div class="flex flex-col sm:flex-row gap-2 items-center w-full md:w-auto">
        
        <!-- SELECTOR DE NIVEL (SOLO PARA MULTIPLICAR) -->
        <div v-if="operation === 'mult'" class="flex bg-white p-1 rounded-lg border border-slate-200 shadow-sm">
            <button @click="difficulty = 1" :class="`px-3 py-1 rounded-md text-xs sm:text-sm font-bold transition-all ${difficulty === 1 ? themeClasses.light + ' ' + themeClasses.textLight : 'text-slate-400 hover:text-slate-600'}`">Nivel 1</button>
            <button @click="difficulty = 2" :class="`px-3 py-1 rounded-md text-xs sm:text-sm font-bold transition-all ${difficulty === 2 ? themeClasses.light + ' ' + themeClasses.textLight : 'text-slate-400 hover:text-slate-600'}`">Nivel 2</button>
        </div>

        <div class="flex bg-white p-1 rounded-lg border border-slate-200 shadow-sm">
            <button @click="isNotebookMode = false" :class="`px-2 py-1 rounded-md flex items-center gap-2 text-xs sm:text-sm font-bold transition-all ${!isNotebookMode ? themeClasses.light + ' ' + themeClasses.textLight : 'text-slate-400 hover:text-slate-600'}`"><ListOrdered :size="16"/> Rápida</button>
            <button @click="isNotebookMode = true" :class="`px-2 py-1 rounded-md flex items-center gap-2 text-xs sm:text-sm font-bold transition-all ${isNotebookMode ? 'bg-yellow-100 text-yellow-700' : 'text-slate-400 hover:text-slate-600'}`"><Book :size="16"/> Cuaderno</button>
        </div>

        <div class="flex flex-row gap-2 items-center bg-white p-1.5 rounded-xl shadow-sm border border-slate-200">
            <div class="flex items-center gap-1 px-2 border-r border-slate-200">
            <span class="text-xs text-slate-500 font-bold">Tabla:</span>
            <select v-model="selectedNumber" class="font-black text-base text-slate-700 bg-transparent outline-none cursor-pointer">
                <option value="random">Aleatoria</option>
                <option v-for="n in 10" :key="n" :value="n">{{ n }}</option>
            </select>
            </div>
            <button @click="generateExercises" :class="`p-1.5 rounded-lg text-white font-bold shadow-md active:scale-95 transition-all ${themeClasses.btn}`"><RefreshCw :size="18" /></button>
        </div>
      </div>
    </div>

    <!-- MODO RÁPIDO -->
    <div v-if="!isNotebookMode">
       <div class="max-w-4xl mx-auto w-full mb-4 flex gap-2">
           <button @click="generateExercises" class="flex-1 py-2 bg-white border-2 border-slate-200 text-slate-500 font-bold rounded-xl hover:text-red-500 hover:border-red-200 hover:bg-red-50 transition-colors flex items-center justify-center gap-2 text-sm"><Eraser :size="18" /> Reiniciar</button>
           <button @click="showTable = !showTable" :class="`flex-1 py-2 font-bold rounded-xl border-2 flex items-center justify-center gap-2 transition-colors text-sm ${showTable ? themeClasses.light + ' ' + themeClasses.textLight + ' ' + themeClasses.border : 'bg-white border-slate-200 text-slate-500'}`"><component :is="showTable ? EyeOff : Eye" :size="18" /> <span class="hidden sm:inline">{{ showTable ? 'Ocultar' : 'Ver Tabla' }}</span></button>
       </div>
       
       <div class="max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8 w-full">
           <div :class="`flex flex-col gap-4 ${showTable ? 'lg:col-span-9' : 'lg:col-span-12'}`">
           <div class="bg-white rounded-2xl shadow-lg border border-slate-200 p-4 grid grid-cols-1 sm:grid-cols-2 gap-x-8 gap-y-4">
             <div v-for="ex in exercises" :key="ex.id" class="flex items-center justify-between p-2 border-b border-slate-100 last:border-0 sm:border-0 hover:bg-slate-50 rounded-lg transition-colors">
               <div class="flex items-center gap-2 text-2xl sm:text-3xl font-bold text-slate-700 font-numbers">
                 <span class="w-6 sm:w-8 text-right">{{ ex.left }}</span>
                 <span :class="themeClasses.textLight">{{ ex.operator }}</span>
                 <span class="w-6 sm:w-8">{{ ex.right }}</span>
                 <span class="text-slate-300">=</span>
               </div>
               <div class="relative">
                 <input :ref="(el) => setQuickRef(ex.id, el)" type="tel" autocomplete="off" :name="`q-${ex.id}`" data-lpignore="true" :value="userInputs[ex.id]" @input="(e) => handleInput(ex.id, e.target.value)" :disabled="isSuccess" placeholder="?" :class="`w-20 h-12 sm:w-24 sm:h-14 text-center text-2xl sm:text-3xl font-bold rounded-xl border-2 outline-none transition-all font-numbers ${userInputs[ex.id] && parseInt(userInputs[ex.id]) === ex.result ? 'bg-green-100 border-green-400 text-green-700' : (userInputs[ex.id] ? 'bg-red-50 border-red-300 text-red-500' : 'bg-slate-50 border-slate-200 focus:border-blue-400 focus:bg-white')} ${activeInputId === ex.id ? 'ring-4 ring-yellow-400 bg-yellow-50 z-20 scale-110 shadow-lg' : ''}`" />
                 <div v-if="userInputs[ex.id] && parseInt(userInputs[ex.id]) === ex.result" class="absolute -right-6 top-1/2 -translate-y-1/2 text-green-500 animate-bounce"><Check :size="24" stroke-width="4" /></div>
               </div>
             </div>
           </div>
         </div>
         <div v-if="showTable" class="lg:col-span-3">
           <div class="bg-white rounded-2xl shadow-xl border border-slate-200 overflow-hidden sticky top-4">
             <div class="bg-slate-100 p-3 border-b border-slate-200 flex items-center gap-2 font-bold text-slate-700 text-sm"><HelpCircle :size="18" /> Tabla de Ayuda</div>
             <div class="divide-y divide-slate-100">
               <div v-for="ex in exercises" :key="'help-'+ex.id" class="px-4 py-2 flex justify-between text-xs sm:text-sm font-medium text-slate-600"><span>{{ ex.left }} {{ ex.operator }} {{ ex.right }}</span><span class="font-bold text-blue-600">{{ ex.result }}</span></div>
             </div>
           </div>
         </div>
       </div>
    </div>

    <!-- MODO CUADERNO -->
    <div v-if="isNotebookMode" class="w-full flex justify-center">
        <!-- Pasamos DIFICULTAD y OPERACIÓN al componente -->
        <VerticalExercise :key="refreshKey" :operation="props.operation" :difficulty="difficulty" />
    </div>

  </div>
</template>

<style scoped>
.font-numbers { font-family: 'Nunito', sans-serif; font-weight: 800; }
</style>