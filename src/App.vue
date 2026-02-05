
<template>
  <main>
    <div v-if="showModal" class="overlay">
      <div class="modal">
        <textarea v-model="newNote" name="note" id="note" cols="30" rows="10"></textarea>
        <p v-if="errorMessage">{{ errorMessage }}</p>
        <button @click="addnote">add note</button>
        <button class="close" @click="showModal = false">close</button>
      </div>
    </div>
    <div class="container">
      <header>
        <h1>Note</h1>
        <button @click="showModal = true">Add New Note</button>
      </header>
      <div class="card-container">
        <div v-for="(note,index) in notes" class="card" :style="{backgroundColor:note.backgroundColor}">
          <p class="main-text">{{ note.text }}</p>
          <div style="display: flex;flex-direction: column;">
            <p class="date">{{ note.date.toLocaleString("en-US") }}</p>
            <div style="display: flex;gap: 4px;">
              <button @click.prevent="onUpdate(index)" class="btn-event" style="background-color: yellow;">update</button>
              <button @click.prevent="onDelete(index)" class="btn-event" style="background-color: red;">delete</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </main>
  <div style="position: fixed;bottom: 0;width: 100%; padding: 10px;">
    <div style="display: flex;">
      <span>❤️</span>
    </div>
  </div>
</template>
<script setup>
  import { ref } from 'vue'

  const showModal = ref(false)
  const isUpdate = ref(false)

  const newNote = ref("") // add string from textarea
  const editingIndex = ref(null)

  const notes = ref([]);// push newNote to ref([//here-object]);

  const errorMessage = ref("");

  function randomeColor(){
    return "hsl(" + Math.random() * 360 + ", 100%, 75% )";
  }

  const addnote = () =>{
    if(newNote.value.length <= 0){
      return errorMessage.value = "please write some text.";
    }

    // update place
    if(editingIndex.value !== null){
      notes.value[editingIndex.value].text = newNote.value
      editingIndex.value = null
    }else{
      // new Note
      notes.value.push({
        text:newNote.value,
        date: new Date(),
        backgroundColor: randomeColor(),
      })
    }

    showModal.value = false;
    newNote.value = "";
    errorMessage.value = "";
  }

  const onUpdate = (index) => {
    showModal.value = true
    isUpdate.value = true
    editingIndex.value = index
    newNote.value = notes.value[index].text
  }

  const onDelete = (index) => {
    notes.value.splice(index,1)
  } 
</script>


