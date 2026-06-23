<script setup>
defineProps({
  todo: Object
})

const emit = defineEmits(['delete-todo'])
</script>

<template>
  <li class="todo-item">
    <label>
      <input
        type="checkbox"
        v-model="todo.completed"
      />

      <span :class="{ done: todo.completed }">
        {{ todo.text }}
      </span>
    </label>

    <button
      class="delete-btn"
      @click="emit('delete-todo', todo.id)"
    >
      Удалить
    </button>
  </li>
</template>