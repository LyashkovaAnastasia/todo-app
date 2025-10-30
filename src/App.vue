<template>
  <div>
    <h1>Список дел</h1>

    <div class="tasks">
      <TaskItem
        v-for="task in tasks"
        :key="task.id"
        :task="task"
      />
    </div>

    <p v-if="tasks.length === 0">Задач нет</p>
  </div>
</template>

<script setup>
import TaskItem from "./components/TaskItem.vue";

const tasks = [
  { id: 1, title: "Сделать ногти", text: "Записаться на ногти" },
  { id: 2, title: "Сдать на права", text: "Записаться на вождение" },
  { id: 3, title: "Погулять с собакой", text: "Выгулить собаку" },
];
</script>

<style scoped>
.tasks {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
</style>