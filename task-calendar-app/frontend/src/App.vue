<template>
  <div id="app">
    <header>
      <h1 class="h1">📅 Calendário de Tarefas</h1>
      <Button 
        label="Novo Evento" 
        icon="pi pi-plus" 
        @click="openCreateModal"
      />
    </header>
    <main>
      <EventCalendar />
    </main>
  </div>
</template>

<script setup>
import EventCalendar from './components/EventCalendar.vue'
import Button from 'primevue/button'

const openCreateModal = () => {
  // O componente EventCalendar gerencia seu próprio modal
  // Esta função poderia emitir um evento ou usar um store
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
  background: #000000;
}

#app {
  min-height: 100vh;

}

.h1 {
  color: #00ff0d;
   }

header {
  background: rgb(0, 0, 0);
  padding: 20px;
  box-shadow: 0 2px 4px rgb(255, 255, 255);
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}
</style>