<script setup>
import { ref, computed, nextTick, onMounted } from 'vue';
import SmartGuide from './SmartGuide.vue';
import SimpleConfetti from './SimpleConfetti.vue';

const props = defineProps({
  operation: { type: String, default: 'add' },
  difficulty: { type: Number, default: 1 }
});

const showConfetti = ref(false);

// --- GENERACIÓN INTELIGENTE (BLINDADA) ---
const generateRandomExercise = (id) => {
  let top, bot;
  
  if (props.operation === 'sub') {
    // RESTAS (INTOCABLE)
    top = Math.floor(Math.random() * 800) + 200; 
    let tUnit = top % 10;
    let bUnit = Math.min(9, tUnit + Math.floor(Math.random() * 4) + 1); 
    let tempBot = Math.floor(Math.random() * (top - 100));
    bot = (tempBot - (tempBot % 10)) + bUnit;
    if (bot > top) bot = top - 10; 
    
  } else if (props.operation === 'mult') {
    if (props.difficulty === 2) {
        // NIVEL 2 (BLINDADO)
        top = Math.floor(Math.random() * 90) + 10; 
        bot = Math.floor(Math.random() * 90) + 10; 
    } else {
        // NIVEL 1 (BLINDADO)
        top = Math.floor(Math.random() * 900) + 100;
        bot = Math.floor(Math.random() * 9) + 1; 
    }
  } else {
    // SUMAS (BLINDADO)
    top = Math.floor(Math.random() * 900) + 100; 
    bot = Math.floor(Math.random() * 900) + 100; 
  }
  
  return { id, top, bot, completed: false, inputs: {} };
};

const exercises = ref([
  generateRandomExercise(1),
  generateRandomExercise(2)
]);

const activeExerciseIndex = ref(0);
const activeCell = ref(null); 

const getDigits = (num) => num.toString().split('').reverse().map(Number);
const getPlaceName = (i) => {
    if (i === 0) return 'unidades';
    if (i === 1) return 'decenas';
    if (i === 2) return 'centenas';
    return 'valores';
};

// --- LÓGICA MATEMÁTICA ---
const computedExercises = computed(() => {
  return exercises.value.map((ex) => {
    if (props.operation === 'mult' && props.difficulty === 2) {
       return processMultLevel2(ex);
    }
    return processStandardOperation(ex);
  });
});

// PROCESADOR ESTÁNDAR (BLINDADO)
const processStandardOperation = (ex) => {
    const topDigits = getDigits(ex.top);
    const botDigits = getDigits(ex.bot); 
    const cols = Math.max(topDigits.length, botDigits.length);
    const columns = [];
    
    let carry = 0; 
    const loopLimit = (props.operation === 'sub') ? cols : cols + 1; 

    for (let i = 0; i < loopLimit; i++) {
      if (i >= cols && carry === 0) break;

      const t = topDigits[i] || 0;
      const b = props.operation === 'mult' ? ex.bot : (botDigits[i] || 0);
      
      let resDigit, nextCarry, valTotal;
      let showOval = false;
      let ovalValue = 0;

      if (props.operation === 'sub') {
        let effectiveTop = t - carry;
        let needsBorrow = false;
        if (effectiveTop < b) {
          needsBorrow = true;
          valTotal = (effectiveTop + 10) - b;
          nextCarry = 1; 
        } else {
          valTotal = effectiveTop - b;
          nextCarry = 0;
        }
        resDigit = valTotal;
        if (carry > 0 || needsBorrow) {
            showOval = true;
            ovalValue = needsBorrow ? (effectiveTop + 10) : effectiveTop;
        }
      } else if (props.operation === 'mult') {
        valTotal = (t * b) + carry;
        resDigit = valTotal % 10;
        nextCarry = Math.floor(valTotal / 10);
        showOval = i > 0 && carry > 0;
        ovalValue = carry; 
      } else {
        valTotal = t + b + carry;
        resDigit = valTotal % 10;
        nextCarry = Math.floor(valTotal / 10);
        showOval = i > 0 && carry > 0; 
        ovalValue = carry;
      }
      
      columns.push({
        colIdx: i,
        top: t,
        bot: props.operation === 'mult' ? null : b,
        isExtraCol: i >= cols, 
        expectedResult: resDigit,
        expectedCarry: nextCarry,
        prevCarry: carry,
        showOval,
        ovalValue,
        fullBot: ex.bot 
      });
      carry = nextCarry;
    }
    return { ...ex, processedCols: columns, totalCols: columns.length, isMultL2: false };
};

// PROCESADOR MULT NIVEL 2 (BLINDADO)
const processMultLevel2 = (ex) => {
    const topDigits = getDigits(ex.top);
    const botDigits = getDigits(ex.bot);
    
    // FASE 1: Unidades
    const row1Cols = [];
    let carry = 0;
    const unitMult = botDigits[0];
    for(let i=0; i < topDigits.length || carry > 0; i++) {
        const t = topDigits[i] || 0;
        const val = (t * unitMult) + carry;
        row1Cols.push({ digit: val % 10, carryVal: Math.floor(val / 10), prevCarry: carry, topDigit: t, multDigit: unitMult });
        carry = Math.floor(val / 10);
    }

    // FASE 2: Decenas
    const row2Cols = [];
    carry = 0;
    const tenMult = botDigits[1];
    for(let i=0; i < topDigits.length || carry > 0; i++) {
        const t = topDigits[i] || 0;
        const val = (t * tenMult) + carry;
        row2Cols.push({ digit: val % 10, carryVal: Math.floor(val / 10), prevCarry: carry, topDigit: t, multDigit: tenMult });
        carry = Math.floor(val / 10);
    }

    // FASE 3: Suma
    const num1 = parseInt(row1Cols.map(c => c.digit).reverse().join(''));
    const num2 = parseInt(row2Cols.map(c => c.digit).reverse().join('')) * 10; 
    const sumCols = [];
    const totalDigits = getDigits(num1 + num2);
    carry = 0;
    for(let i=0; i < totalDigits.length; i++) {
        const d1 = i < row1Cols.length ? row1Cols[i].digit : 0;
        const d2 = (i > 0 && (i-1) < row2Cols.length) ? row2Cols[i-1].digit : 0;
        const val = d1 + d2 + carry;
        sumCols.push({ digit: val % 10, carryVal: Math.floor(val / 10), prevCarry: carry, d1, d2 });
        carry = Math.floor(val / 10);
    }

    const maxCols = Math.max(row1Cols.length, row2Cols.length + 1, sumCols.length);
    const gridIndices = Array.from({length: maxCols}, (_, i) => i);

    return { 
        ...ex, 
        isMultL2: true, 
        row1: row1Cols, 
        row2: row2Cols, 
        sumRow: sumCols, 
        topDigits, 
        botDigits, 
        totalCols: maxCols,
        gridIndices 
    };
};

// --- CEREBRO DEL BÚHO ---
const owlAdvice = computed(() => {
  if (!activeCell.value) return "Toca el primer número para empezar.";
  
  const { exIdx, type, colIdx, rowId } = activeCell.value;
  const currentEx = computedExercises.value[exIdx];
  if (!currentEx || currentEx.completed) return ""; 

  // === MULTIPLICACIÓN NIVEL 2 (BLINDADO) ===
  if (currentEx.isMultL2) {
      if (rowId === 'r1') {
          const col = currentEx.row1[colIdx];
          if (!col) return "Sigue adelante.";
          if (type === 'carry') return `Llevamos ${col.prevCarry}. Escríbelo en el óvalo para sumarlo después.`;
          
          let msg = `Multiplica: ${col.multDigit} (abajo) x ${col.topDigit} (arriba) = ${col.multDigit * col.topDigit}.`;
          if (col.prevCarry > 0) {
              const prod = col.multDigit * col.topDigit;
              msg += ` Suma la llevada: ${prod} + ${col.prevCarry} = ${prod + col.prevCarry}.`;
          }
          if (col.carryVal > 0) msg += ` Escribe el ${col.digit} aquí y lleva el ${col.carryVal} al siguiente óvalo.`;
          else msg += ` Escribe el ${col.digit} aquí abajo.`;
          return msg;
      }
      // ... (Resto de Mult Nivel 2 igual)
      if (rowId === 'r2') {
          const col = currentEx.row2[colIdx - 1]; 
          if (!col) return "Espacio vacío.";
          if (type === 'carry') return `¡Nueva llevada! Escribe ${col.prevCarry} en el óvalo limpio.`;
          let msg = `Multiplica la decena: ${col.multDigit} x ${col.topDigit} = ${col.multDigit * col.topDigit}.`;
          if (col.prevCarry > 0) {
              const prod = col.multDigit * col.topDigit;
              msg += ` Más ${col.prevCarry} de llevada = ${prod + col.prevCarry}.`;
          }
          if (col.carryVal > 0) msg += ` Escribe el ${col.digit} y lleva el ${col.carryVal}.`;
          else msg += ` Escribe el ${col.digit} en su lugar.`;
          return msg;
      }
      if (rowId === 'sum') {
          const col = currentEx.sumRow[colIdx];
          if (!col) return "";
          if (type === 'carry') return `Llevada de la suma: ${col.prevCarry}. Escríbela.`;
          let msg = `Suma final: ${col.d1} + ${col.d2}`;
          if (col.prevCarry > 0) msg += ` + ${col.prevCarry} (llevada)`;
          msg += ` = ${col.digit + col.carryVal*10}.`;
          if (col.carryVal > 0) msg += ` Pon el ${col.digit} abajo y lleva ${col.carryVal}.`;
          else msg += ` Escribe el ${col.digit}.`;
          return msg;
      }
      return "Sigue así.";
  }

  // === MODO ESTÁNDAR (Sumar, Restar, Mult N1) ===
  const colData = currentEx.processedCols[colIdx];
  if (!colData) return "";
  const { top, bot, prevCarry, expectedResult, expectedCarry, ovalValue, isExtraCol, fullBot } = colData;
  const op = props.operation;
  const place = getPlaceName(colIdx); 

  if (type === 'carry') {
    if (op === 'sub') {
        // --- DETALLE DIDÁCTICO PARA RESTAS ---
        
        // Caso: Necesito pedir prestado (El de arriba es menor)
        if (expectedCarry > 0) {
             // Caso complejo: Yo también había prestado antes (Ej: el 0 en 102 - 5)
             if (prevCarry > 0) {
                 return `Este ${top} prestó 1 (quedó en ${top-1}). A ${top-1} no le puedes quitar ${bot}. Pide prestado 1 y se convierte en ${ovalValue}.`;
             }
             // Caso estándar: 2 - 9
             return `A ${top} no le puedes quitar ${bot}. Pide 1 prestado a la izquierda. El ${top} se convierte en ${ovalValue}. Escríbelo en el óvalo.`;
        }
        
        // Caso: Yo presté (Soy el vecino generoso)
        if (prevCarry > 0) {
            return `Como el ${top} prestó 1 a su vecino, se queda en ${ovalValue}. Táchalo y escribe ${ovalValue} en el óvalo.`;
        }
    }
    
    // BLINDAJE MULT N1
    if (op === 'mult') return `Escribe el ${ovalValue} que llevas a las ${place}.`;
    // BLINDAJE SUMA
    return `Escribe el ${ovalValue} de la llevada.`;
  }
  
  if (type === 'result') {
    if (op === 'sub') {
      if (colData.showOval) return `Ahora resta el nuevo valor: ${ovalValue} - ${bot} = ${expectedResult}. Escríbelo abajo.`;
      return `Resta: ${top} - ${bot} = ${expectedResult}. Escríbelo abajo.`;
    }
    
    // BLINDAJE MULT N1 y SUMA
    if (op === 'mult') {
        if (isExtraCol) return `Ya terminamos. Baja el ${prevCarry} que llevabas.`;
        const mult = fullBot; 
        const digit = top;
        const product = mult * digit;
        if (prevCarry > 0) {
            const total = product + prevCarry;
            if (expectedCarry > 0) return `Multiplica ${mult}x${digit}=${product}. Más ${prevCarry} = ${total}. Escribe ${expectedResult} y lleva ${expectedCarry}.`;
            else return `Multiplica ${mult}x${digit}=${product}. Más ${prevCarry} = ${total}. Escribe ${expectedResult}.`;
        } else {
            if (expectedCarry > 0) return `Multiplica ${mult}x${digit}=${product}. Escribe ${expectedResult} y lleva ${expectedCarry}.`;
            else return `Multiplica ${mult}x${digit}=${product}. Escribe ${expectedResult}.`;
        }
    }
    
    const sumTotal = top + bot + prevCarry;
    if (isExtraCol) return `Baja la llevada: ${prevCarry}.`;
    if (prevCarry === 0) {
      if (expectedCarry === 0) return `Suma: ${top} + ${bot} = ${sumTotal}.`;
      else return `Suma: ${top} + ${bot} = ${sumTotal}. Escribe ${expectedResult} y lleva ${expectedCarry}.`;
    } else {
      return `Suma con llevada: ${prevCarry} + ${top} + ${bot} = ${sumTotal}.`;
    }
  }
  return "¡Tú puedes!";
});

// --- ACCIONES ---
const resetExercises = () => {
  showConfetti.value = false;
  exercises.value = [generateRandomExercise(1), generateRandomExercise(2)];
  activeExerciseIndex.value = 0;
  activeCell.value = null;
  autoFocusFirstCell();
};

const getId = (exIdx, idStr) => `in-${exIdx}-${idStr}`;

const autoFocusFirstCell = () => {
  nextTick(() => {
    const ex0 = computedExercises.value[0];
    if (!ex0) return;
    
    let firstId;
    let initialType = 'result';
    let initialCol = 0;
    let initialRowId = null;

    if (ex0.isMultL2) {
        firstId = getId(0, 'r1-0');
        initialType = 'result';
        initialRowId = 'r1';
    } else {
        const col0 = ex0.processedCols[0];
        const type = (props.operation === 'sub' && col0.showOval) ? 'carry' : 'result';
        initialType = type;
        firstId = getId(0, `c0-${type}`);
    }
    
    const el = document.getElementById(firstId);
    if (el) { 
        el.focus(); 
        handleFocus(0, initialType, initialCol, initialRowId); 
    }
  });
};

onMounted(() => { autoFocusFirstCell(); });

const handleInput = (exIdx, rawVal, expectedVal, nextStepFn) => {
  const val = parseInt(rawVal);
  if (isNaN(val)) return;

  if (val === expectedVal) {
      const inputId = document.activeElement.id;
      exercises.value[exIdx].inputs[inputId] = 'correct';
      nextTick(() => nextStepFn());
  } else {
      const inputId = document.activeElement.id;
      exercises.value[exIdx].inputs[inputId] = 'error';
  }
};

// --- NAVEGACIÓN INTELIGENTE (BLINDADA) ---
const nextStepMultL2 = (exIdx, rowId, colIdx, exData) => {
    let nextId = null;
    let nextCol = colIdx + 1; 
    
    if (rowId === 'r1') {
        const rowData = exData.row1;
        if (nextCol < rowData.length && rowData[nextCol].prevCarry > 0) {
            nextId = getId(exIdx, `oval-${nextCol}`);
        } else if (nextCol < rowData.length) {
            nextId = getId(exIdx, `r1-${nextCol}`);
        } else { 
            clearOvals(exIdx); 
            nextId = getId(exIdx, `r2-1`); 
        }
    } 
    else if (rowId === 'r2') {
        const rowData = exData.row2;
        const dataIdx = colIdx - 1; 
        const nextDataIdx = dataIdx + 1;
        
        if (nextDataIdx < rowData.length && rowData[nextDataIdx].prevCarry > 0) {
            nextId = getId(exIdx, `oval-${nextCol}`);
        } else if (nextDataIdx < rowData.length) {
            nextId = getId(exIdx, `r2-${nextCol}`);
        } else { 
            clearOvals(exIdx); 
            nextId = getId(exIdx, `sum-0`); 
        }
    }
    else if (rowId === 'sum') {
        const rowData = exData.sumRow;
        if (nextCol < rowData.length && rowData[nextCol].prevCarry > 0) {
            nextId = getId(exIdx, `oval-${nextCol}`);
        } else if (nextCol < rowData.length) {
            nextId = getId(exIdx, `sum-${nextCol}`);
        } else {
            finishExercise(exIdx);
            return;
        }
    }
    if (nextId) document.getElementById(nextId)?.focus();
};

const clearOvals = (exIdx) => {
    const keys = Object.keys(exercises.value[exIdx].inputs);
    keys.forEach(k => { if (k.includes('oval')) exercises.value[exIdx].inputs[k] = ''; });
    const inputs = document.querySelectorAll(`input[id^="in-${exIdx}-oval"]`);
    inputs.forEach(el => el.value = '');
};

const nextStepStandard = (exIdx, colIdx, type, currentEx) => {
    let nextId = null;
    
    // Lógica de Resta (Encadenada)
    if (props.operation === 'sub') {
        if (type === 'carry') {
            const colData = currentEx.processedCols[colIdx];
            // Si hay que pedir prestado al siguiente, cadena continúa
            if (colData.expectedCarry > 0) {
                nextId = getId(exIdx, `c${colIdx+1}-carry`);
            } else {
                // Fin cadena, buscar el resultado pendiente más a la derecha
                for(let i=0; i<=colIdx; i++) {
                    if (exercises.value[exIdx].inputs[`in-${exIdx}-c${i}-result`] !== 'correct') {
                        nextId = getId(exIdx, `c${i}-result`);
                        break;
                    }
                }
                if (!nextId) nextId = getId(exIdx, `c${colIdx}-result`);
            }
        } else { // Result
            if (colIdx + 1 < currentEx.processedCols.length) {
                const nextCol = currentEx.processedCols[colIdx + 1];
                if (nextCol.showOval) nextId = getId(exIdx, `c${colIdx+1}-carry`);
                else nextId = getId(exIdx, `c${colIdx+1}-result`);
            } else {
                finishExercise(exIdx);
                return;
            }
        }
    } 
    // Lógica Estándar (Suma / Mult N1)
    else {
        if (type === 'result') {
            if (colIdx + 1 < currentEx.processedCols.length) {
                const nextCol = currentEx.processedCols[colIdx + 1];
                if (nextCol.showOval) nextId = getId(exIdx, `c${colIdx+1}-carry`);
                else nextId = getId(exIdx, `c${colIdx+1}-result`);
            } else {
                finishExercise(exIdx);
                return;
            }
        } else { 
            nextId = getId(exIdx, `c${colIdx}-result`);
        }
    }
    
    if (nextId) document.getElementById(nextId)?.focus();
};

const finishExercise = (exIdx) => {
  exercises.value[exIdx].completed = true;
  if (exIdx === exercises.value.length - 1) {
    showConfetti.value = true;
    activeCell.value = null;
  } else {
    const nextExIdx = exIdx + 1;
    activeExerciseIndex.value = nextExIdx;
    setTimeout(() => {
      const nextEx = computedExercises.value[nextExIdx];
      let nextId;
      if (nextEx.isMultL2) nextId = getId(nextExIdx, 'r1-0');
      else {
          const col0 = nextEx.processedCols[0];
          const type = (props.operation === 'sub' && col0.showOval) ? 'carry' : 'result';
          nextId = getId(nextExIdx, `c0-${type}`);
      }
      const el = document.getElementById(nextId);
      if (el) { el.scrollIntoView({ behavior: 'smooth', block: 'center' }); el.focus(); }
    }, 600);
  }
};

const handleFocus = (exIdx, type, colIdx, rowId) => {
  if (exercises.value[exIdx].completed) return;
  activeExerciseIndex.value = exIdx;
  if (rowId) activeCell.value = { exIdx, type, colIdx, rowId };
  else activeCell.value = { exIdx, type, colIdx };
};

const isCellActive = (exIdx, colIdx, type, rowId) => {
    const active = activeCell.value;
    if (!active) return false;
    if (active.exIdx !== exIdx) return false;
    if (active.type !== type) return false;
    if (rowId && active.rowId !== rowId) return false;
    return active.colIdx === colIdx;
};

const getInputClass = (exIdx, id, type = 'normal') => {
  const status = exercises.value[exIdx].inputs[id];
  const isCompleted = exercises.value[exIdx].completed;
  
  let base = "text-center font-bold transition-all duration-200 outline-none ";
  if (type === 'oval') base += "w-8 h-8 rounded-full border-2 text-sm mb-1 ";
  else base += "w-12 h-14 rounded-lg border-2 text-2xl ";

  if (isCompleted) return base + "bg-green-50 border-green-200 text-green-700 opacity-60";
  if (status === 'correct') return base + "bg-green-100 border-green-500 text-green-800 shadow-md scale-105";
  if (status === 'error') return base + "bg-red-50 border-red-500 text-red-600 animate-shake";
  
  if (type === 'oval') return base + "bg-white border-red-200 text-red-500 placeholder-red-200 shadow-inner focus:ring-2 focus:ring-yellow-300 focus:border-yellow-400 focus:bg-yellow-50";
  return base + "bg-white border-slate-300 text-blue-700 border-dashed focus:ring-4 focus:ring-yellow-200 focus:border-yellow-400 focus:bg-yellow-50";
};

const opSymbol = computed(() => {
    if (props.operation === 'sub') return '-';
    if (props.operation === 'mult') return 'x';
    return '+';
});
</script>

<template>
  <div class="pb-24 w-full max-w-xl mx-auto relative font-sans pt-2">
    <SimpleConfetti :isActive="showConfetti" />

    <div class="flex flex-col items-center gap-8 px-3">
      <div v-for="(exercise, exIdx) in computedExercises" :key="exercise.id" class="w-full flex flex-col gap-2">
        
        <div v-if="activeExerciseIndex === exIdx" class="w-full mb-1 animate-fade-in flex justify-center">
             <SmartGuide :currentAdvice="owlAdvice" />
        </div>

        <div class="relative p-6 rounded-[1.5rem] transition-all duration-500 border-[3px] w-full shadow-[0_6px_0_rgb(253,224,71)]"
          :class="[ exercise.completed ? 'bg-green-50 border-green-200' : 'bg-yellow-50 border-yellow-400' ]">
          
          <div class="absolute -top-3 -left-2 bg-yellow-400 text-white font-black text-lg w-10 h-10 rounded-full flex items-center justify-center shadow-md border-4 border-white">
            {{ exIdx + 1 }}
          </div>

          <!-- MODO MULTIPLICACIÓN NIVEL 2 -->
          <div v-if="exercise.isMultL2" class="flex flex-col items-center">
              <div class="inline-flex flex-col items-end">
                  
                  <!-- GRID PRINCIPAL -->
                  <div class="flex flex-row-reverse gap-3 mb-2">
                      <div v-for="i in exercise.gridIndices" :key="i" class="flex flex-col items-center">
                          <div class="h-8 flex items-end justify-center">
                              <input v-if="i > 0" 
                                 :id="getId(exIdx, `oval-${i}`)"
                                 type="tel" maxlength="1"
                                 :class="[getInputClass(exIdx, getId(exIdx, `oval-${i}`), 'oval'), isCellActive(exIdx, i, 'carry', activeCell?.rowId) ? 'ring-2 ring-yellow-400 bg-yellow-50' : '']"
                                 @input="e => handleInput(exIdx, e.target.value, 
                                    (activeCell?.rowId === 'r1' ? exercise.row1[i]?.prevCarry : 
                                     (activeCell?.rowId === 'r2' ? exercise.row2[i-1]?.prevCarry : exercise.sumRow[i]?.prevCarry)), 
                                    () => {
                                        const rId = activeCell?.rowId;
                                        const nextId = getId(exIdx, `${rId}-${i}`); 
                                        document.getElementById(nextId)?.focus();
                                    }
                                 )"
                                 @focus="handleFocus(exIdx, 'carry', i, activeCell?.rowId || 'r1')"
                              />
                          </div>
                          <div class="w-12 text-center text-4xl font-bold text-slate-700">
                              {{ exercise.topDigits[i] !== undefined ? exercise.topDigits[i] : '' }}
                          </div>
                      </div>
                  </div>

                  <!-- MULTIPLICADOR -->
                  <div class="flex flex-row-reverse gap-3 border-b-4 border-slate-800 pb-2 mb-2 relative pr-0">
                      <span class="absolute right-full mr-4 top-0 text-2xl font-black text-slate-400">x</span>
                      
                      <div v-for="i in exercise.gridIndices" :key="i" class="w-12 text-center text-4xl font-bold text-slate-700">
                          {{ exercise.botDigits[i] !== undefined ? exercise.botDigits[i] : '' }}
                      </div>
                  </div>

                  <!-- FILA 1 -->
                  <div class="flex flex-row-reverse gap-3 mb-2">
                      <div v-for="i in exercise.gridIndices" :key="i">
                          <input v-if="exercise.row1[i]"
                              :id="getId(exIdx, `r1-${i}`)" type="tel" maxlength="1"
                              :class="[getInputClass(exIdx, getId(exIdx, `r1-${i}`)), isCellActive(exIdx, i, 'result', 'r1') ? 'ring-4 ring-yellow-200 border-yellow-400 bg-yellow-50' : '']"
                              @input="e => handleInput(exIdx, e.target.value, exercise.row1[i].digit, () => nextStepMultL2(exIdx, 'r1', i, exercise))"
                              @focus="handleFocus(exIdx, 'result', i, 'r1')"
                          />
                          <div v-else class="w-12 h-14"></div>
                      </div>
                  </div>

                  <!-- FILA 2 -->
                  <div class="flex flex-row-reverse gap-3 mb-2">
                      <div v-for="i in exercise.gridIndices" :key="i">
                          <div v-if="i === 0" class="w-12 h-14 border-2 border-dashed border-slate-200 rounded-lg flex items-center justify-center text-slate-300 font-bold bg-slate-50">0</div>
                          
                          <input v-else-if="exercise.row2[i-1]"
                              :id="getId(exIdx, `r2-${i}`)" type="tel" maxlength="1"
                              :class="[getInputClass(exIdx, getId(exIdx, `r2-${i}`)), isCellActive(exIdx, i, 'result', 'r2') ? 'ring-4 ring-yellow-200 border-yellow-400 bg-yellow-50' : '']"
                              @input="e => handleInput(exIdx, e.target.value, exercise.row2[i-1].digit, () => nextStepMultL2(exIdx, 'r2', i, exercise))"
                              @focus="handleFocus(exIdx, 'result', i, 'r2')"
                          />
                          <div v-else class="w-12 h-14"></div>
                      </div>
                  </div>

                  <!-- FILA SUMA -->
                  <div class="w-full border-b-4 border-slate-300 mb-2"></div>
                  <div class="flex flex-row-reverse gap-3">
                      <div v-for="i in exercise.gridIndices" :key="i">
                          <input v-if="exercise.sumRow[i]"
                              :id="getId(exIdx, `sum-${i}`)" type="tel" maxlength="1"
                              :class="[getInputClass(exIdx, getId(exIdx, `sum-${i}`)), isCellActive(exIdx, i, 'result', 'sum') ? 'ring-4 ring-yellow-200 border-yellow-400 bg-yellow-50' : '']"
                              @input="e => handleInput(exIdx, e.target.value, exercise.sumRow[i].digit, () => nextStepMultL2(exIdx, 'sum', i, exercise))"
                              @focus="handleFocus(exIdx, 'result', i, 'sum')"
                          />
                          <div v-else class="w-12 h-14"></div>
                      </div>
                  </div>
              </div> 
          </div>

          <!-- MODO ESTÁNDAR (Sumar, Restar, Mult N1) -->
          <div v-else class="flex flex-row-reverse justify-center gap-2 sm:gap-4">
            <div v-for="col in exercise.processedCols" :key="col.colIdx" class="flex flex-col items-center gap-0.5">
              
              <!-- ÓVALO -->
              <div class="h-10 flex items-end justify-center mb-0.5">
                 <input v-if="col.showOval" 
                   :id="getId(exIdx, `c${col.colIdx}-carry`)" 
                   type="tel" 
                   :maxlength="operation === 'sub' ? 2 : 1" 
                   :class="[getInputClass(exIdx, getId(exIdx, `c${col.colIdx}-carry`), 'oval'), isCellActive(exIdx, col.colIdx, 'carry') ? 'ring-2 ring-yellow-400 bg-yellow-50' : '']"
                   @input="e => handleInput(exIdx, e.target.value, col.ovalValue, () => nextStepStandard(exIdx, col.colIdx, 'carry', exercise))" 
                   @focus="handleFocus(exIdx, 'carry', col.colIdx)"
                   autocomplete="off" 
                   :disabled="exercise.completed" />
              </div>

              <div class="w-14 h-12 flex items-center justify-center text-3xl sm:text-4xl font-mono font-bold text-slate-700">
                  {{ col.isExtraCol ? '' : col.top }}
              </div>
              
              <div class="w-14 h-12 flex items-center justify-center text-3xl sm:text-4xl font-mono font-bold text-slate-700 border-b-[5px] border-slate-800 relative">
                <span v-if="col.colIdx === exercise.totalCols - 1 && !col.isExtraCol" class="absolute -left-6 top-1 text-2xl text-slate-400 font-black">{{ opSymbol }}</span>
                {{ col.isExtraCol ? '' : (props.operation === 'mult' ? (col.colIdx === 0 ? col.fullBot : '') : col.bot) }}
              </div>

              <!-- RESULTADO -->
              <input :id="getId(exIdx, `c${col.colIdx}-result`)" type="tel" maxlength="1" class="mt-2"
                :class="[getInputClass(exIdx, getId(exIdx, `c${col.colIdx}-result`)), isCellActive(exIdx, col.colIdx, 'result') ? 'ring-4 ring-yellow-200 border-yellow-400 bg-yellow-50' : '']"
                @input="e => handleInput(exIdx, e.target.value, col.expectedResult, () => nextStepStandard(exIdx, col.colIdx, 'result', exercise))" 
                @focus="handleFocus(exIdx, 'result', col.colIdx)"
                autocomplete="off" :disabled="exercise.completed" />
            </div>
          </div>
          
          <div v-if="exercise.completed" class="absolute inset-0 flex items-center justify-center pointer-events-none z-10">
             <span class="text-8xl opacity-40 text-green-600 rotate-12 animate-pulse">✓</span>
          </div>
        </div>
      </div> 
    </div>
  </div>
</template>

<style scoped>
input::-webkit-outer-spin-button, input::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
.font-mono { font-family: 'Courier New', Courier, monospace; }
.animate-fade-in { animation: fadeIn 0.5s ease-out; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(-10px); } to { opacity: 1; transform: translateY(0); } }
</style>