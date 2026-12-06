<script setup lang="ts">
import { ref, computed, watch } from 'vue'

interface Todo {
  id: number
  text: string
  done: boolean
}

const todos = ref<Todo[]>(JSON.parse(localStorage.getItem('todos') ?? '[]'))
const newTodo = ref('')
const filters = ['all', 'active', 'done'] as const
type Filter = typeof filters[number]

const filter = ref<Filter>('all')

const filtered = computed(() => {
  if (filter.value === 'active') return todos.value.filter(t => !t.done)
  if (filter.value === 'done') return todos.value.filter(t => t.done)
  return todos.value
})

const remaining = computed(() => todos.value.filter(t => !t.done).length)

function addTodo() {
  const text = newTodo.value.trim()
  if (!text) return
  todos.value.push({ id: Date.now(), text, done: false })
  newTodo.value = ''
}

function removeTodo(id: number) {
  todos.value = todos.value.filter(t => t.id !== id)
}

watch(todos, v => localStorage.setItem('todos', JSON.stringify(v)), { deep: true })
</script>

<template>
  <main>
    <h1>To do</h1>

    <form @submit.prevent="addTodo">
      <input v-model="newTodo" placeholder="What needs doing?" />
      <button type="submit">Add</button>
    </form>

    <ul>
      <li v-for="todo in filtered" :key="todo.id">
        <input type="checkbox" v-model="todo.done" />
        <span :class="{ done: todo.done }">{{ todo.text }}</span>
        <button @click="removeTodo(todo.id)">✕</button>
      </li>
    </ul>

    <p>{{ remaining }} left</p>

    <div>
      <button v-for="f in filters" :key="f" @click="filter = f">
        {{ f }}
      </button>
    </div>
  </main>
</template>

<style>
.done {
  text-decoration: line-through;
  opacity: 0.6;
}
</style>