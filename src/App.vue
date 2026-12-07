<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import './assets/todo.css'

interface TodoList { id: string; name: string }
interface Todo { id: number; listId: string; text: string; done: boolean; important: boolean; myDay: boolean }

// Smart lists are virtual views; they filter todos instead of storing their own tasks.
const smartLists = [
  { id: 'myday', name: 'My Day', icon: '☀' },
  { id: 'important', name: 'Important', icon: '☆' },
]

// Restore the complete app state so lists and tasks survive page refreshes.
const stored = JSON.parse(localStorage.getItem('todo-app') ?? 'null')

const lists = ref<TodoList[]>(stored?.lists ?? [
  { id: 'tasks', name: 'Tasks' },
  { id: 'groceries', name: 'Groceries' },
  { id: 'subs', name: 'Review subscriptions' },
])
const todos = ref<Todo[]>(stored?.todos ?? [
  { id: 1, listId: 'groceries', text: 'Milk', done: false, important: false, myDay: true },
  { id: 2, listId: 'groceries', text: 'Oregano', done: false, important: false, myDay: false },
  { id: 3, listId: 'subs', text: 'Cancel unused streaming plan', done: false, important: true, myDay: false },
])
const activeId = ref<string>(stored?.activeId ?? 'myday')

const newTodo = ref('')
const newList = ref('')
const showCompleted = ref(true)

// Persist state whenever a list, todo, or the selected view changes.
watch([lists, todos, activeId], () => {
  localStorage.setItem('todo-app', JSON.stringify({ lists: lists.value, todos: todos.value, activeId: activeId.value }))
}, { deep: true })

const isSmart = computed(() => smartLists.some(l => l.id === activeId.value))
const title = computed(() =>
  smartLists.find(l => l.id === activeId.value)?.name ??
  lists.value.find(l => l.id === activeId.value)?.name ?? 'Tasks'
)
const today = new Date().toLocaleDateString('en-GB', { weekday: 'long', day: 'numeric', month: 'long' })

// Smart views match todo flags, while custom and default lists match listId.
function inList(t: Todo, id: string) {
  if (id === 'myday') return t.myDay
  if (id === 'important') return t.important
  return t.listId === id
}

const visible = computed(() => todos.value.filter(t => inList(t, activeId.value)))
const open = computed(() => visible.value.filter(t => !t.done))
const completed = computed(() => visible.value.filter(t => t.done))
const count = (id: string) => todos.value.filter(t => !t.done && inList(t, id)).length

function addTodo() {
  const text = newTodo.value.trim()
  if (!text) return
  // Smart views receive flags instead of a list-specific listId.
  todos.value.push({
    id: Date.now(),
    text,
    done: false,
    listId: isSmart.value ? 'tasks' : activeId.value,
    important: activeId.value === 'important',
    myDay: activeId.value === 'myday',
  })
  newTodo.value = ''
}

function removeTodo(id: number) {
  todos.value = todos.value.filter(t => t.id !== id)
}

function addList() {
  const name = newList.value.trim()
  if (!name) return
  const id = `list-${Date.now()}`
  lists.value.push({ id, name })
  activeId.value = id
  newList.value = ''
}

function removeList(id: string) {
  lists.value = lists.value.filter(l => l.id !== id)
  // Remove orphaned tasks when their containing list is deleted.
  todos.value = todos.value.filter(t => t.listId !== id)
  activeId.value = 'myday'
}
</script>

<template>
  <div class="app">
    <aside class="sidebar">
      <nav>
        <button
          v-for="l in smartLists" :key="l.id"
          class="nav-item" :class="{ active: activeId === l.id }"
          @click="activeId = l.id"
        >
          <span class="nav-icon">{{ l.icon }}</span>
          <span class="nav-name">{{ l.name }}</span>
          <span class="nav-count" v-if="count(l.id)">{{ count(l.id) }}</span>
        </button>

        <hr />

        <button
          v-for="l in lists" :key="l.id"
          class="nav-item" :class="{ active: activeId === l.id }"
          @click="activeId = l.id"
        >
          <span class="nav-icon">☰</span>
          <span class="nav-name">{{ l.name }}</span>
          <span class="nav-count" v-if="count(l.id)">{{ count(l.id) }}</span>
        </button>
      </nav>

      <form class="new-list" @submit.prevent="addList">
        <span class="plus">+</span>
        <input v-model="newList" placeholder="New list" aria-label="New list name" />
      </form>
    </aside>

    <main class="main" :class="{ 'is-myday': activeId === 'myday' }">
      <header class="header">
        <div>
          <h1>{{ title }}</h1>
          <p v-if="activeId === 'myday'" class="subtitle">{{ today }}</p>
        </div>
        <button
          v-if="!isSmart && activeId !== 'tasks'"
          class="ghost" @click="removeList(activeId)"
        >Delete list</button>
      </header>

      <form class="add" @submit.prevent="addTodo">
        <span class="plus">+</span>
        <input v-model="newTodo" placeholder="Add a task" aria-label="Add a task" />
      </form>

      <p v-if="!visible.length" class="empty">No tasks here yet. Add one above.</p>

      <ul class="tasks">
        <li v-for="t in open" :key="t.id" class="task">
          <button class="check" :aria-label="`Complete ${t.text}`" @click="t.done = true"></button>
          <span class="text">{{ t.text }}</span>
          <button class="icon-btn" :class="{ on: t.myDay }" aria-label="Toggle My Day" @click="t.myDay = !t.myDay">☀</button>
          <button class="icon-btn" :class="{ on: t.important }" aria-label="Toggle important" @click="t.important = !t.important">
            {{ t.important ? '★' : '☆' }}
          </button>
          <button class="icon-btn danger" aria-label="Delete task" @click="removeTodo(t.id)">✕</button>
        </li>
      </ul>

      <section v-if="completed.length">
        <button class="completed-toggle" @click="showCompleted = !showCompleted">
          <span :class="{ rotated: showCompleted }">›</span> Completed {{ completed.length }}
        </button>
        <ul v-if="showCompleted" class="tasks">
          <li v-for="t in completed" :key="t.id" class="task">
            <button class="check checked" :aria-label="`Mark ${t.text} as not done`" @click="t.done = false"></button>
            <span class="text done">{{ t.text }}</span>
            <button class="icon-btn danger" aria-label="Delete task" @click="removeTodo(t.id)">✕</button>
          </li>
        </ul>
      </section>
    </main>
  </div>
</template>