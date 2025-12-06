<script setup>
import { ref, computed } from 'vue'

// --- Состояние (State) ---
const passwordLength = ref(12)
const includeUppercase = ref(true)
const includeNumbers = ref(true)
const includeSymbols = ref(false)
const generatedPassword = ref('')
const showCopiedMessage = ref(false)

// --- Логика генерации ---
const generatePassword = () => {
  const lowercase = 'abcdefghijklmnopqrstuvwxyz'
  const uppercase = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
  const numbers = '0123456789'
  const symbols = '!@#$%^&*()_+~`|}{[]:;?><,./-='

  let charset = lowercase
  if (includeUppercase.value) charset += uppercase
  if (includeNumbers.value) charset += numbers
  if (includeSymbols.value) charset += symbols

  let retVal = ''
  for (let i = 0, n = charset.length; i < passwordLength.value; ++i) {
    retVal += charset.charAt(Math.floor(Math.random() * n))
  }

  generatedPassword.value = retVal
  showCopiedMessage.value = false
}

// --- Оценка сложности пароля (Вычисляемое свойство) ---
const passwordStrength = computed(() => {
  let score = 0
  if (passwordLength.value >= 8) score++
  if (passwordLength.value >= 12) score++
  if (includeUppercase.value) score++
  if (includeNumbers.value) score++
  if (includeSymbols.value) score++

  if (score <= 2) return { text: 'Слабый', color: '#ff4d4d' }
  if (score <= 4) return { text: 'Средний', color: '#ffa64d' }
  return { text: 'Надёжный', color: '#4dff88' }
})

// --- Работа с буфером обмена ---
const copyToClipboard = async () => {
  if (!generatedPassword.value) return

  try {
    await navigator.clipboard.writeText(generatedPassword.value)
    showCopiedMessage.value = true
    setTimeout(() => {
      showCopiedMessage.value = false
    }, 2000)
  } catch (err) {
    console.error('Не удалось скопировать текст: ', err)
    alert('Ошибка при копировании')
  }
}

// Генерируем пароль при первой загрузке
generatePassword()
</script>

<template>
  <div class="container">
    <h1>Генератор паролей</h1>

    <!-- Блок с результатом -->
    <div class="result-container">
      <input
          type="text"
          readonly
          :value="generatedPassword"
          placeholder="Нажмите 'Сгенерировать'"
      />
      <button @click="copyToClipboard" class="btn-copy" title="Скопировать">
        📋
      </button>
      <span v-if="showCopiedMessage" class="copied-msg">Скопировано!</span>
    </div>

    <!-- Индикатор сложности -->
    <div class="strength-meter">
      Сложность:
      <span :style="{ color: passwordStrength.color, fontWeight: 'bold' }">
        {{ passwordStrength.text }}
      </span>
    </div>

    <!-- Настройки -->
    <div class="settings">
      <div class="setting">
        <label>Длина пароля: {{ passwordLength }}</label>
        <input
            type="range"
            min="4"
            max="32"
            v-model.number="passwordLength"
            @input="generatePassword"
        />
      </div>

      <div class="setting checkbox">
        <input type="checkbox" id="uppercase" v-model="includeUppercase" @change="generatePassword" />
        <label for="uppercase">Заглавные буквы (A-Z)</label>
      </div>

      <div class="setting checkbox">
        <input type="checkbox" id="numbers" v-model="includeNumbers" @change="generatePassword" />
        <label for="numbers">Цифры (0-9)</label>
      </div>

      <div class="setting checkbox">
        <input type="checkbox" id="symbols" v-model="includeSymbols" @change="generatePassword" />
        <label for="symbols">Спецсимволы (!@#$)</label>
      </div>
    </div>

    <button class="btn-generate" @click="generatePassword">
      Сгенерировать новый
    </button>
  </div>
</template>

<style scoped>

.container {
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  background-color: rgba(31, 38, 83, 0.72);
  color: white;
  border-radius: 10px;
  font-family: sans-serif;
  box-shadow: 0 4px 15px rgba(0,0,0,0.3);
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}

.result-container {
  position: relative;
  display: flex;
  margin-bottom: 10px;
}

.result-container input {
  flex-grow: 1;
  padding: 10px;
  font-size: 18px;
  border: none;
  border-radius: 5px 0 0 5px;
  background: #ecf0f1;
  color: #333;
}

.btn-copy {
  padding: 10px 15px;
  border: none;
  background: #3498db;
  cursor: pointer;
  border-radius: 0 5px 5px 0;
  font-size: 18px;
}

.btn-copy:hover {
  background: #2980b9;
}

.copied-msg {
  position: absolute;
  top: -25px;
  right: 0;
  background: #2ecc71;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
  animation: fadein 0.3s;
}

.strength-meter {
  margin-bottom: 20px;
  text-align: right;
  font-size: 14px;
}

.settings {
  background: rgba(255, 255, 255, 0.1);
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.setting {
  margin-bottom: 12px;
  display: flex;
  flex-direction: column;
}

.setting.checkbox {
  flex-direction: row;
  align-items: center;
  gap: 10px;
}

input[type="range"] {
  width: 100%;
  cursor: pointer;
}

input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.btn-generate {
  width: 100%;
  padding: 12px;
  background-color: #cc0d0d;
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 16px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.2s;
}

.btn-generate:hover {
  background-color: #c0392b;
}

@keyframes fadein {
  from { opacity: 0; transform: translateY(5px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>