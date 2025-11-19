<script setup lang="ts"></script>

<template>
  <h1>Ejemplo: Store `counter` y componentes</h1>

  <section class="counter">
    <p><strong>Count:</strong> {{ counter.count }}</p>
    <p><strong>Double Count:</strong> {{ counter.doubleCount }}</p>
    <button @click="counter.increment()">Incrementar</button>
  </section>

  <section class="component-example">
    <Greeting name="María" @greeted="handleGreeted">
      <template #default>
        <p>Hola desde el slot por defecto — puedes poner cualquier contenido aquí.</p>
      </template>
      <template #footer>
        <small>Pie de Greeting (slot named "footer").</small>
      </template>
    </Greeting>

    <p v-if="lastGreet" class="last-greet">{{ lastGreet }}</p>
  </section>
</template>

<style scoped></style>

<script setup lang="ts">
import { ref } from 'vue'
import Greeting from './components/Greeting.vue'
import { useCounterStore } from './stores/counter'

const counter = useCounterStore()
const lastGreet = ref('')

function handleGreeted(name: string) {
  lastGreet.value = `Último saludo de: ${name}`
}
</script>

<style scoped>
.app { font-family: system-ui, Arial, sans-serif; padding: 1.25rem }
.counter { margin-bottom: 1rem }
.counter p { margin: 0.25rem 0 }
button { background:#3b82f6; color:white; border:none; padding:0.5rem 0.75rem; border-radius:0.25rem }
.component-example { margin-top: 1.25rem }
.last-greet { margin-top: 0.5rem; color:#374151 }
</style>
