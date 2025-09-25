<template>
  <div class="container">
    <h1>Calculadora de Propinas</h1>

    <div class="input-group">
      <label>Total de la cuenta ($)</label>
      <input type="number" v-model.number="bill" placeholder="Ej. 500" />
    </div>

    <div class="input-group">
      <label>Porcentaje de propina (%)</label>
      <input type="number" v-model.number="tipPercent" placeholder="Ej. 10" />
    </div>

    <div class="input-group">
      <label>Número de personas</label>
      <input type="number" v-model.number="people" min="1" placeholder="Ej. 2" />
    </div>

    <div class="results">
      <p><span>Propina total:</span> ${{ tip.toFixed(2) }}</p>
      <p><span>Total a pagar:</span> ${{ total.toFixed(2) }}</p>
      <p v-if="people > 1"><span>Por persona:</span> ${{ perPerson.toFixed(2) }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue"

const bill = ref(0)
const tipPercent = ref(10)
const people = ref(1)

const tip = computed(() => (bill.value * tipPercent.value) / 100)
const total = computed(() => bill.value + tip.value)
const perPerson = computed(() => total.value / people.value)
</script>


