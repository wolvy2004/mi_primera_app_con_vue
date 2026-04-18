<template>
  <div class="bar" :style="{ width: progress }"></div>
</template>
<script setup>
import { computed, ref } from "vue";

const props = defineProps({
  total: { type: Number, default: 0 },
  progreso: { type: Number, default: 0 },
});
const porcentaje = ref("");
const progress = computed(() => {   
  if (props.total === 0) {
    return 0 + "%";
  }

  const progreso = (100 / props.total) * props.progreso;
  console.log(progreso + "%");
  return progreso + "%";
});
</script>
<style lang="css" scoped>
.bar {
  width: 0;
  height: 5px;
  background-color: green;
  transition: 1s all;
}
</style>
