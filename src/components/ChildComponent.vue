<template>
  <div class="child-component">
    <h2>Child Component</h2>
    <p>This component is currently mounted.</p>
  </div>
</template>

<script>
import { onUnmounted } from 'vue';

export default {
  setup() {
    onUnmounted(() => {
      console.log('ChildComponent has been unmounted!');
      alert('Child Component removed from DOM!');
    });
  },
};
</script>

<style scoped>
.child-component {
  border: 1px solid blue;
  padding: 10px;
  margin-top: 20px;
}
</style>