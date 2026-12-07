<template>
  <q-page padding>
    <div class="q-pa-md">
  <div class="q-gutter-md" style="max-width: 300px">
    <q-input v-model="ime" label="Unesi ime" />
    <q-input v-model="prezime" label="Unesi prezime" />
  </div>
</div>
<div class="q-pa-md q-gutter-sm">
  <q-btn color="purple" label="Spremi" @click="spremi" />
</div>
<div class="q-pa-md row items-start q-gutter-md">
  <q-card class="my-card" v-if="rezultat">
    <q-card-section>
      {{ rezultat }}
    </q-card-section>
  </q-card>
</div>
  </q-page>
</template>

<script setup>
 import {ref} from 'vue'
 const ime= ref('')
 const prezime= ref('')
 const rezultat= ref('')

 function spremi(){
  rezultat.value=ime.value+''+prezime.value
 }
 console.log(rezultat.value)
</script>
