<template>
  <div class="app">
    <h1>Список дел</h1>
    <div class="tasks-list">
      <TaskItem 
        v-for="task in tasks" 
        :key="task.id" 
        :task="task" 
      />
    </div>
  </div>
</template>

<script>
import TaskItem from './components/TaskItem.vue'

export default {
  name: 'App',
  components: {
    TaskItem
  },
  data() {
    return {
      tasks: [
        {
          id: 1,
          title: 'Изучить Vue.js',
          text: 'Пройти основы Vue.js и создать первое приложение'
        },
        {
          id: 2,
          title: 'Сделать домашнее задание',
          text: 'Завершить проект "Список дел" и выложить на GitHub'
        },
        {
          id: 3,
          title: 'Изучить компоненты',
          text: 'Разобраться с созданием и использованием компонентов Vue'
        },
        {
          id: 4,
          title: 'Работа с props',
          text: 'Понять как передавать данные между компонентами через props'
        },
        {
          id: 5,
          title: 'Почитать книгу',
          text: 'Почитать книгу 1 час'
        },
        {
          id: 6,
          title: 'Сходить в спортзал',
          text: 'Тренировка в спортзале'
        },
        {
          id: 7,
          title: 'Заправить машину',
          text: 'Заехать на заправку и заправить машину'
        }
      ]
    }
  }
}
</script>

<style>
.app {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #2c3e50;
}

.tasks-list {
  margin-top: 20px;
}
</style>