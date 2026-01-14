<script setup>
import { reactive, ref } from 'vue';

const newTodo = ref('')
const todos = reactive([
  { id: 1, text: "Learn Vue" },
  { id: 2, text: "Build a todo app" },
])

const addTodo = () => {
  if (newTodo.value.trim() === "") return
  const todo = {
    id: todos.length + 1,
    text: newTodo.value
  }
  todos.push(todo)
  newTodo.value = ""
}

const text = ref("hello")
const multiText = ref("")
const checked = ref()
const checkedNames = ref([])
const radioChecked = ref()
const selected = ref()

const firstOption = ref("first option")
const secondOption = ref("second option")
</script>

<template>
  <div>
    <input type="text" v-model="newTodo" @keyup.="addTodo" />
    <button @click="addTodo">Add todo</button>
    <ul>
      <li v-for="todo in todos" :key="todo.id">{{ todo.text }}</li>
    </ul>
  </div>
  <div>
    <p>Text: {{ text }}</p>
    <input v-model.lazy="text" />

    <p>Multi Text: {{ multiText }}</p>
    <textarea v-model="multiText" placeholder="Input your message" />

    <p>Checkbox: {{ checked }}</p>
    <input id="a" type="checkbox" v-model="checked" true-value="yes" false-value="no" />

    <p>Multi Checkbox: {{ checkedNames }}</p>
    <input id="a" type="checkbox" v-model="checkedNames" :value="firstOption" />
    <label for="a">A</label>
    <input id="b" type="checkbox" v-model="checkedNames" :value="secondOption" />
    <label for="b">B</label>

    <p>Radio: {{ radioChecked }}</p>
    <input id="a" type="radio" v-model="radioChecked" value="A" />
    <label for="a">A</label>
    <input id="b" type="radio" v-model="radioChecked" value="B" />
    <label for="b">B</label>
    <input id="c" type="radio" v-model="radioChecked" value="C" />
    <label for="c">C</label>

    <p>Select: {{ selected }}</p>
    <select v-model="selected">
      <option disabled value="">Please select one</option>
      <option>A</option>
      <option>B</option>
      <option>C</option>
    </select>

  </div>
</template>

<style scoped></style>
