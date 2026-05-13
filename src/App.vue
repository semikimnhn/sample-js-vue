<script setup>
import { ref, reactive } from 'vue';

let nextId = 5;
const columns = reactive([
  { id: 'todo', title: 'Todo', cards: [
    { id: 1, text: 'Write integration tests' },
    { id: 2, text: 'Update API docs' }
  ]},
  { id: 'doing', title: 'Doing', cards: [
    { id: 3, text: 'Refactor auth middleware' }
  ]},
  { id: 'done', title: 'Done', cards: [
    { id: 4, text: 'Deploy nginx static config' }
  ]}
]);

const inputs = reactive({ todo: '', doing: '', done: '' });
const dragOver = ref(null);
const dragging = ref(null);

function onDragStart(e, colId, cardId) {
  dragging.value = { colId, cardId };
  e.dataTransfer.effectAllowed = 'move';
}
function onDragEnd() {
  dragging.value = null;
  dragOver.value = null;
}
function onDragOver(e, colId) {
  e.preventDefault();
  dragOver.value = colId;
}
function onDragLeave(colId) {
  if (dragOver.value === colId) dragOver.value = null;
}
function onDrop(targetColId) {
  if (!dragging.value) return;
  const { colId, cardId } = dragging.value;
  if (colId === targetColId) { dragOver.value = null; return; }
  const src = columns.find(c => c.id === colId);
  const tgt = columns.find(c => c.id === targetColId);
  const idx = src.cards.findIndex(c => c.id === cardId);
  if (idx >= 0) tgt.cards.push(src.cards.splice(idx, 1)[0]);
  dragOver.value = null;
}
function addCard(colId) {
  const text = inputs[colId].trim();
  if (!text) return;
  const col = columns.find(c => c.id === colId);
  col.cards.push({ id: nextId++, text });
  inputs[colId] = '';
}
</script>

<template>
  <div class="app">
    <h1>Kanban Board</h1>
    <div class="board">
      <div
        v-for="col in columns"
        :key="col.id"
        class="col"
        :class="{ 'drag-over': dragOver === col.id }"
        @dragover="onDragOver($event, col.id)"
        @dragleave="onDragLeave(col.id)"
        @drop="onDrop(col.id)"
      >
        <h2>{{ col.title }} ({{ col.cards.length }})</h2>
        <div
          v-for="card in col.cards"
          :key="card.id"
          class="card"
          :class="{ dragging: dragging?.cardId === card.id }"
          draggable="true"
          @dragstart="onDragStart($event, col.id, card.id)"
          @dragend="onDragEnd"
        >{{ card.text }}</div>
        <div class="add">
          <input
            v-model="inputs[col.id]"
            placeholder="Add a card..."
            @keyup.enter="addCard(col.id)"
          />
          <button @click="addCard(col.id)">Add</button>
        </div>
      </div>
    </div>
  </div>
</template>
