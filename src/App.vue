<script setup>

import { ref, computed } from 'vue'

// Monto ingresado por el usuario
const amount = ref(1)

// Monedas disponibles
const currencies = ['USD', 'EUR', 'ARS', 'BRL', 'CLP', 'UYU']

// Selecciones actuales
const from = ref('USD')
const to   = ref('ARS')

// Tasas relativas a USD 

const ratesUSD = {
  USD: 1,
  EUR: 0.85,
  ARS: 1440,   
  BRL: 5.45,
  CLP: 956,
  UYU: 44
}

// Tasa de conversión actual (from -> to): rate = (USD->to) / (USD->from)
const rate = computed(() => {
  const rFrom = ratesUSD[from.value]
  const rTo   = ratesUSD[to.value]
  return rTo / rFrom
})

// Resultado convertido
const result = computed(() => {
  const a = Number(amount.value)
  if (isNaN(a) || a <= 0) return 0
  return (a * rate.value).toFixed(2)
})


// Intercambiar monedas
function swap() {
  const aux = from.value
  from.value = to.value
  to.value = aux
}

// Formateo básico
function format(n, code) {
  
  return new Intl.NumberFormat('es-AR', {
    style: 'currency',
    currency: code
  }).format(n)
}
</script>

<template>
  <main class="container">
    <div class="header-section">
      <h1>Convertidor de Divisas</h1>
      <p class="subtitle">Vue + Vite • TP</p>
    </div>

    <section class="card">
      <!-- Sección de Importe con diseño destacado -->
      <div class="amount-section">
        <label class="amount-label">Importe</label>
        <div class="amount-input-wrapper">
          <span class="currency-symbol">$</span>
          <input
            type="number"
            step="0.01"
            min="0"
            v-model="amount"
            placeholder="0.00"
            class="amount-input"
          />
        </div>
      </div>

      <!-- Sección de conversión con layout vertical mejorado -->
      <div class="conversion-section">
        <div class="currency-box from-box">
          <label>Desde</label>
          <select v-model="from" class="currency-select">
            <option v-for="c in currencies" :key="c" :value="c">{{ c }}</option>
          </select>
        </div>

        <div class="swap-container">
          <button type="button" @click="swap" class="swap-btn" title="Intercambiar">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M7 16V4M7 4L3 8M7 4L11 8M17 8V20M17 20L21 16M17 20L13 16"/>
            </svg>
          </button>
        </div>

        <div class="currency-box to-box">
          <label>Hacia</label>
          <select v-model="to" class="currency-select">
            <option v-for="c in currencies" :key="c" :value="c">{{ c }}</option>
          </select>
        </div>
      </div>

      <!-- Línea divisoria decorativa -->
      <div class="divider"></div>

      <!-- Resultado con diseño prominente -->
      <div class="result-section">
        <div class="rate-info">
          <span class="rate-label">Tasa de cambio</span>
          <span class="rate-value">1 {{ from }} = {{ rate.toFixed(4) }} {{ to }}</span>
        </div>
        <div class="result-display">
          <span class="result-label">Resultado</span>
          <h2 class="result-value">{{ format(result, to) }}</h2>
        </div>
      </div>
    </section>

    <footer>
      <small></small>
    </footer>
  </main>
</template>

<style scoped>
:root { font-family: Inter, system-ui, Avenir, Helvetica, Arial, sans-serif; }

/* Fondo general celeste */
:global(body) {
  background-color: #b3e5fc;
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

/* Layout */
.container { 
  max-width: 480px; 
  margin: 60px auto 40px; 
  padding: 20px; 
}

.header-section {
  text-align: center;
  margin-bottom: 28px;
}

h1 { 
  margin: 0; 
  font-size: 32px; 
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.5px;
}

.subtitle { 
  color: #475569; 
  margin: 8px 0 0; 
  font-size: 14px;
  font-weight: 500;
}

/* Tarjeta principal con nuevo diseño */
.card {
  position: relative;
  padding: 32px 28px;
  border-radius: 24px;
  background: linear-gradient(135deg, rgba(15,23,42,0.96) 0%, rgba(17,24,39,0.98) 100%);
  border: 1px solid rgba(255,255,255,0.12);
  box-shadow:
    0 24px 48px rgba(2,6,23,0.35),
    0 8px 16px rgba(2,6,23,0.2),
    inset 0 1px 0 rgba(255,255,255,0.08);
  backdrop-filter: blur(12px);
}

/* Sección de Importe */
.amount-section {
  margin-bottom: 28px;
}

.amount-label {
  display: block;
  color: #94a3b8;
  font-size: 13px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 10px;
}

.amount-input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.currency-symbol {
  position: absolute;
  left: 18px;
  color: #60a5fa;
  font-size: 24px;
  font-weight: 600;
  pointer-events: none;
  z-index: 1;
}

.amount-input {
  width: 100%;
  padding: 18px 18px 18px 48px;
  border-radius: 16px;
  background: rgba(2,6,23,0.5);
  border: 2px solid rgba(96,165,250,0.2);
  color: #ffffff;
  font-size: 28px;
  font-weight: 600;
  outline: none;
  transition: all 0.2s ease;
  font-variant-numeric: tabular-nums;
}

.amount-input::placeholder { 
  color: rgba(148,163,184,0.4); 
}

.amount-input:focus {
  border-color: #60a5fa;
  background: rgba(2,6,23,0.7);
  box-shadow: 0 0 0 4px rgba(96,165,250,0.15);
}

/* Sección de conversión */
.conversion-section {
  display: flex;
  gap: 12px;
  align-items: stretch;
  margin-bottom: 24px;
}

.currency-box {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.currency-box label {
  color: #94a3b8;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.currency-select {
  width: 100%;
  padding: 14px 16px;
  border-radius: 12px;
  background: rgba(2,6,23,0.6);
  border: 1px solid rgba(148,163,184,0.25);
  color: #ffffff;
  font-size: 16px;
  font-weight: 600;
  outline: none;
  cursor: pointer;
  transition: all 0.2s ease;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg width='12' height='8' viewBox='0 0 12 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M1 1.5L6 6.5L11 1.5' stroke='%2394a3b8' stroke-width='2' stroke-linecap='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 14px center;
  padding-right: 40px;
}

.currency-select:hover {
  border-color: rgba(148,163,184,0.4);
  background-color: rgba(2,6,23,0.75);
}

.currency-select:focus {
  border-color: #60a5fa;
  box-shadow: 0 0 0 3px rgba(96,165,250,0.2);
}

/* Botón de intercambio */
.swap-container {
  display: flex;
  align-items: flex-end;
  padding-bottom: 2px;
}

.swap-btn {
  padding: 14px;
  border-radius: 12px;
  background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  border: none;
  color: #ffffff;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px rgba(59,130,246,0.3);
}

.swap-btn:hover {
  transform: rotate(180deg) scale(1.08);
  box-shadow: 0 6px 20px rgba(59,130,246,0.4);
  background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
}

.swap-btn:active {
  transform: rotate(180deg) scale(0.95);
}

.swap-btn svg {
  width: 20px;
  height: 20px;
}

/* Línea divisoria */
.divider {
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(148,163,184,0.2) 20%, rgba(148,163,184,0.2) 80%, transparent);
  margin: 24px 0;
}

/* Sección de resultado */
.result-section {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.rate-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  background: rgba(59,130,246,0.08);
  border-radius: 10px;
  border: 1px solid rgba(59,130,246,0.15);
}

.rate-label {
  color: #94a3b8;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.rate-value {
  color: #60a5fa;
  font-size: 14px;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.result-display {
  text-align: center;
  padding: 20px;
  background: linear-gradient(135deg, rgba(59,130,246,0.1) 0%, rgba(37,99,235,0.05) 100%);
  border-radius: 16px;
  border: 1px solid rgba(96,165,250,0.2);
}

.result-label {
  display: block;
  color: #94a3b8;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 8px;
}

.result-value {
  font-size: 36px;
  font-weight: 700;
  margin: 0;
  color: #ffffff;
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.5px;
  transition: transform 0.2s ease;
}

.result-value:hover {
  transform: scale(1.03);
}

/* Footer */
footer { 
  margin-top: 24px; 
  text-align: center;
  color: #64748b;
  font-size: 13px;
}
</style>