<template>
  <div>
    <h1>Parent Component</h1>
    <button @click="toggleChild">{{ btnText }}</button>
    <div v-if="showChild">
      <ChildComponent />
    </div>
  </div>
</template>

<script>
import ChildComponent from './ChildComponent.vue';

export default {
  components: {
    ChildComponent,
  },
  data() {
    return {
      showChild: true,
    };
  },
  computed: {
    btnText() {
      return this.showChild ? 'Unmount Child' : 'Mount Child';
    },
  },
  methods: {
    toggleChild() {
      this.showChild = !this.showChild;
    },
  },
};
</script>