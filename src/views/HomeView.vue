<script setup>
import { reactive } from 'vue'

const payload = reactive([
  { file: null, date: null },
  { file: null, date: null },
  { file: null, date: null },
])

function showMe() {
  console.log(payload)
}
function addRow() {
  console.log(payload.length)
  if (payload.length < 5) {
    payload.push({ file: null, date: null })
  }
}
function deleteRow() {
  console.log(payload.length)
  if (payload.length > 1) {
    payload.pop()
  }
}
</script>

<template>
  <h1>You did it!</h1>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
  <v-form>
    <v-row v-for="(item, index) in payload" :key="item.date">
      <v-col cols="12" md="4">
        <v-file-input label="File" v-model="payload[index].file"></v-file-input>
      </v-col>
      <v-col cols="12" md="4">
        <v-date-input label="Date" v-model="payload[index].date"></v-date-input>
      </v-col>
      <v-col cols="12" md="4">
        <v-btn variant="flat" color="success" @click="addRow">+</v-btn>
        <v-btn variant="flat" color="info" @click="deleteRow">-</v-btn>
      </v-col>
    </v-row>
    <v-btn variant="flat" color="primary" @click="showMe">Wha?</v-btn>
  </v-form>
</template>

<style scoped></style>
