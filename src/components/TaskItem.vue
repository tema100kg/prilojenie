<template>
  <div class="task-item">
    <h3 class="task-title">{{ task.title }}</h3>
    <p class="task-text">{{ task.text }}</p>
  </div>
</template>

<script>
export default {
  name: 'TaskItem',
  props: {
    task: {
      type: Object,
      required: true
    }
  }
}
</script>

<style scoped>
.task-item {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
  margin: 10px 0;
  background: #f9f9f9;
}

.task-title {
  margin: 0 0 8px 0;
  color: #2c3e50;
}

.task-text {
  margin: 0;
  color: #555;
}
</style>