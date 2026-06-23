<script setup>
import { ref, computed } from 'vue'
import TodoItem from './components/TodoItem.vue'

const newTodo = ref('')
const todos = ref([])

const addTodo = () => {
  if (!newTodo.value.trim()) return

  todos.value.push({
    id: Date.now(),
    text: newTodo.value,
    completed: false
  })

  newTodo.value = ''
}

const removeTodo = (id) => {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

const completedCount = computed(() => {
  return todos.value.filter(todo => todo.completed).length
})
</script>

<template>
  <div class="container">
    <h1>Todo List</h1>

    <div class="input-group">
      <input
        v-model="newTodo"
        @keyup.enter="addTodo"
        placeholder="Введите задачу"
      />

      <button @click="addTodo">
        Добавить
      </button>
    </div>

    <p>
      Выполнено: {{ completedCount }} из {{ todos.length }}
    </p>

    <ul v-if="todos.length">
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @delete-todo="removeTodo"
      />
    </ul>

    <p v-else>Список задач пуст.</p>
  </div>
</template>