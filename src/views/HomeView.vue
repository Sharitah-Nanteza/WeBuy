<template>
  <main>
<div v-xif="color==='red'" style="height: 100px; width:100%; background-color:red"></div>
<div v-xelse-xif="color==='green'" style="height: 100px; width:100%; background-color:green"></div>
<div v-xelse-xif="color==='blue'" style="height: 100px; width:100%; background-color:blue"></div>
<div v-xelse style="height: 100px; width:100%;">Sorry, What's that even!</div>
  </main>
</template>
<script>
export default{
  name: 'HomeView',
  data(){
    return {color:'nitah'}
  }
}
</script>