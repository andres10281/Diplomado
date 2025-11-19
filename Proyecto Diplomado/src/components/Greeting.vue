<script setup lang="ts">
const props = defineProps<{ name?: string }>()
const emit = defineEmits<{
  (e: 'greeted', name: string): void
}>()

function sendGreet() {
  emit('greeted', props.name ?? 'Guest')
}
</script>

<template>
  <section class="greeting">
    <h2>Hello, {{ props.name || 'Guest' }}!</h2>
    <slot>
      <p>Este es el contenido por defecto del slot.</p>
    </slot>
    <slot name="footer"></slot>
    <button @click="sendGreet">Enviar saludo</button>
  </section>
</template>

<style scoped>
.greeting { border: 1px solid #e5e7eb; padding: 1rem; border-radius: 0.5rem }
.greeting h2 { margin: 0 0 0.5rem }
</style>
