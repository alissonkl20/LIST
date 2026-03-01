<template>
  <div class="calendar-container">
    <Calendar 
      v-model="selectedDate" 
      :inline="true"
      :showWeek="true"
      :numberOfMonths="1"
      @date-select="handleDateSelect"
    >
      <template #date="slotProps">
        <div class="date-cell">
          <strong>{{ slotProps.date.day }}</strong>
          <div class="event-dots">
            <span 
              v-for="event in getEventsForDate(slotProps.date)"
              :key="event.id"
              class="event-dot"
              :style="{ backgroundColor: event.color }"
              :title="event.title"
            ></span>
          </div>
        </div>
      </template>
    </Calendar> 

    <!-- Modal para adicionar/editar eventos -->
    <Dialog 
      v-model:visible="showEventModal" 
      :header="editingEvent ? 'Editar Evento' : 'Novo Evento'"
      :modal="true"
      :style="{ width: '450px' }"
    >
      <div class="event-form">
        <FloatLabel>
          <InputText 
            id="title" 
            v-model="eventForm.title" 
            class="w-full"
          />
          <label for="title">Título</label>
        </FloatLabel>

        <FloatLabel class="mt-4">
          <Textarea 
            id="description" 
            v-model="eventForm.description" 
            rows="3" 
            class="w-full"
          />
          <label for="description">Descrição</label>
        </FloatLabel>

        <div class="grid mt-4">
          <div class="col-6">
            <FloatLabel>
              <Calendar 
                id="start" 
                v-model="eventForm.start" 
                showTime 
                hourFormat="24"
                class="w-full"
              />
              <label for="start">Início</label>
            </FloatLabel>
          </div>
          <div class="col-6">
            <FloatLabel>
              <Calendar 
                id="end" 
                v-model="eventForm.end" 
                showTime 
                hourFormat="24"
                class="w-full"
              />
              <label for="end">Fim</label>
            </FloatLabel>
          </div>
        </div>

        <div class="flex align-items-center mt-4">
          <Checkbox 
            id="allDay" 
            v-model="eventForm.all_day" 
            :binary="true"
          />
          <label for="allDay" class="ml-2">Dia inteiro</label>
        </div>

        <div class="mt-4">
          <label class="block mb-2">Cor do evento:</label>
          <div class="flex gap-2">
            <button 
              v-for="color in colors"
              :key="color"
              class="color-option"
              :style="{ backgroundColor: color }"
              :class="{ selected: eventForm.color === color }"
              @click="eventForm.color = color"
            />
          </div>
        </div>
      </div>

      <template #footer>
        <Button 
          label="Cancelar" 
          icon="pi pi-times" 
          @click="showEventModal = false" 
          class="p-button-text"
        />
        <Button 
          v-if="editingEvent"
          label="Excluir" 
          icon="pi pi-trash" 
          @click="deleteEvent" 
          class="p-button-danger"
        />
        <Button 
          :label="editingEvent ? 'Atualizar' : 'Salvar'" 
          icon="pi pi-check" 
          @click="saveEvent" 
          autofocus
        />
      </template>
    </Dialog>

    <!-- Lista de eventos -->
    <div class="events-list mt-4">
      <h3>Eventos do Dia</h3>
      <DataView :value="eventsForSelectedDate">
        <template #list="slotProps">
          <div 
            v-for="event in slotProps.items" 
            :key="event.id"
            class="event-item"
            @click="editEvent(event)"
          >
            <div 
              class="event-color" 
              :style="{ backgroundColor: event.color }"
            />
            <div class="event-info">
              <h4>{{ event.title }}</h4>
              <p>{{ formatEventTime(event) }}</p>
            </div>
          </div>
        </template>
        <template #empty>
          <p class="text-clar">Nenhum evento para este dia</p>
        </template>
      </DataView>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import axios from 'axios'
import Calendar from 'primevue/calendar'
import Dialog from 'primevue/dialog'
import InputText from 'primevue/inputtext'
import Textarea from 'primevue/textarea'
import Button from 'primevue/button'
import Checkbox from 'primevue/checkbox'
import DataView from 'primevue/dataview'
import FloatLabel from 'primevue/floatlabel'
import { format, isSameDay } from 'date-fns'

const API_URL = 'http://127.0.0.1:8000/api'

// Estados
const events = ref([])
const selectedDate = ref(new Date())
const showEventModal = ref(false)
const editingEvent = ref(null)
const colors = ['blue', 'red', 'green', 'yellow', 'purple', 'gray']

const eventForm = reactive({
  title: '',
  description: '',
  start: new Date(),
  end: new Date(),
  all_day: false,
  color: 'blue',
  category: 'task'
})

// Computed
const eventsForSelectedDate = computed(() => {
  return events.value.filter(event => 
    isSameDay(new Date(event.start), selectedDate.value)
  )
})

// Métodos
const fetchEvents = async () => {
  try {
    const response = await axios.get(`${API_URL}/events`)
    events.value = response.data
  } catch (error) {
    console.error('Erro ao carregar eventos:', error)
  }
}

const getEventsForDate = (date) => {
  const dateObj = new Date(date.year, date.month, date.day)
  return events.value.filter(event => 
    isSameDay(new Date(event.start), dateObj)
  )
}

const handleDateSelect = (date) => {
  selectedDate.value = date
  resetForm()
  eventForm.start = date
  eventForm.end = date
  showEventModal.value = true
}

const resetForm = () => {
  editingEvent.value = null
  eventForm.title = ''
  eventForm.description = ''
  eventForm.start = selectedDate.value
  eventForm.end = selectedDate.value
  eventForm.all_day = false
  eventForm.color = 'blue'
}

const saveEvent = async () => {
  try {
    if (editingEvent.value) {
      const response = await axios.put(
        `${API_URL}/events/${editingEvent.value.id}`, 
        eventForm
      )
      const index = events.value.findIndex(e => e.id === editingEvent.value.id)
      events.value[index] = response.data
    } else {
      const response = await axios.post(`${API_URL}/events`, eventForm)
      events.value.push(response.data)
    }
    showEventModal.value = false
    resetForm()
  } catch (error) {
    console.error('Erro ao salvar evento:', error)
  }
}

const editEvent = (event) => {
  editingEvent.value = event
  Object.assign(eventForm, {
    title: event.title,
    description: event.description,
    start: new Date(event.start),
    end: event.end ? new Date(event.end) : new Date(event.start),
    all_day: event.all_day,
    color: event.color
  })
  showEventModal.value = true
}

const deleteEvent = async () => {
  if (!editingEvent.value) return
  
  try {
    await axios.delete(`${API_URL}/events/${editingEvent.value.id}`)
    events.value = events.value.filter(e => e.id !== editingEvent.value.id)
    showEventModal.value = false
    resetForm()
  } catch (error) {
    console.error('Erro ao excluir evento:', error)
  }
}

const formatEventTime = (event) => {
  if (event.all_day) return 'Dia inteiro'
  
  const start = format(new Date(event.start), 'dd/MM/yyyy HH:mm')
  if (!event.end) return start
  
  const end = format(new Date(event.end), 'dd/MM/yyyy HH:mm')
  return `${start} - ${end}`
}

onMounted(() => {
  fetchEvents()
})
</script>

<style scoped>
.calendar-container {
  max-width: 500px;
  margin: 0 auto;
  padding: 60px;
}

.text-clar{
  background-color: #000000;
  text-align: center;
  color: #ffffff;
}

.date-cell {
  position: relative;
  padding: 5px;
}

.event-dots {
  display: flex;
  gap: 2px;
  margin-top: 2px;
}

.event-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}

.event-form {
  padding: 20px;
}

.color-option {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  border: 2px solid transparent;
  cursor: pointer;
  transition: transform 0.2s;
}

.color-option:hover {
  transform: scale(1.1);
}

.color-option.selected {
  border-color: #333;
  transform: scale(1.1);
}

.event-item {
  display: flex;
  align-items: center;
  padding: 10px;
  margin: 5px 0;
  background: #f8f9fa;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s;
}

.event-item:hover {
  background: #e9ecef;
}

.event-color {
  width: 12px;
  height: 12px;
  border-radius: 3px;
  margin-right: 10px;
}

.event-info {
  flex: 1;
}

.event-info h4 {
  margin: 0;
  font-size: 1rem;
}

.event-info p {
  margin: 5px 0 0;
  font-size: 0.8rem;
  color: #666;
}
</style>