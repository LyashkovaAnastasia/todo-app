<template>
  <div class="task-card">
    <h3>{{ task.title }}</h3>
    <p>{{ task.text }}</p>
  </div>
</template>

<script setup>
const props = defineProps({
  task: Object
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap');

:root {
  --color-border: #60a5fa;     
  --color-bg: #eff6ff;         
  --color-text: #0f172a;       
  --color-subtext: #475569;    
  --color-accent: #1e3a8a;     
  --font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
}

.task-card {
  display: flex;
  flex-direction: column;
  gap: 6px;
  border: 1px solid var(--color-border);
  padding: 14px;
  border-radius: 10px;
  background: linear-gradient(180deg, var(--color-bg), #ffffff);
  color: var(--color-text);
  font-family: var(--font-family);
  box-shadow: 0 6px 18px rgba(15, 23, 42, 0.06);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.task-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 30px rgba(15, 23, 42, 0.10);
}

.task-card h3 {
  margin: 0;
  font-weight: 600;
  color: var(--color-accent);
  font-size: 1.05rem;
}

.task-card p {
  margin: 0;
  color: var(--color-subtext);
  font-size: 0.95rem;
  line-height: 1.4;
}
</style>