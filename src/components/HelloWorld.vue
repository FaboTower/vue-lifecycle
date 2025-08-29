<script>
export default {
  data() {
    return {
      contador: 0,
      mostrarIf: true,
      mostrarShow: true,
      nombre: "",
      color: 'black'
    }

  },
  beforeCreate() { console.log('beforeCreate -> data aún no disponible.')},
  created() { console.log('create -> data y métodos disponibles.')},
  beforeMount() { console.log('beforeMount -> template compilado, DOM no inyectado.')},
  mounted() { console.log('mounted -> DOM listo', this.$el)},

  beforeUpdate()  { console.log('beforeUpdate -> algo va a cambiar en el DOM')},
  updated()  { console.log('updated -> DOM actualizado listo')},
  beforeUnmount() { console.log('beforeUnmount -> antes de desaparecer')},
  unmounted() { console.log('unmounted -> componente destruido.')},

  methods: {
    toggleIf() { 
      this.mostrarIf = !this.mostrarIf 
    },
    toggleShow() { this.mostrarShow = !this.mostrarShow }
  }


}
</script>
<template>
  <div :style="{ backgroundColor: color }">
    <p>Contador: {{ contador }}</p>
    <button @click="contador++">+</button>
    <button @click="toggleIf"> Toggle con v-if</button>
    <button @click="toggleShow"> Toggle con v-show</button>

    <p v-if="mostrarIf" > soy un parrafo con <strong>v-if</strong> {{ nombre }}</p>
    <p v-show="mostrarShow" > soy un parrafo con <strong>v-show</strong> {{ nombre }}</p>

    <input type="text" v-model="color" name="nombre" id="nombre">

  </div>
</template>