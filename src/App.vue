<template>
  <div class="bg-black text pt-3" :style="{ height: '100vh' }">
    <h1 class="text-center text-success">ContactOPedia</h1>
    <div class="container">
      <LuckyNumberParentComponent>
        <template #moreInfo>
          <p class="text-center text-danger">
            This is a simple random number generator. You can choose the max
            range and generate a lucky number.
          </p>
        </template>
        <template #learnSlot>
          <p class="text-center text-danger">
            This is an example of how to use slots in Vue. Slots are a powerful
            way to create reusable components.
          </p>
        </template>
      </LuckyNumberParentComponent>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, provide, compile, computed } from "vue";
import LuckyNumber from "./components/LuckyNumber.vue";
import LuckyNumberV2 from "./components/LuckyNumberV2.vue";
import LuckyNumberParentComponent from "./components/LuckyNumberParentComponent.vue";

const newVersion = ref(true);
const currentComponent = computed(() => {
  return newVersion.value ? LuckyNumberV2 : LuckyNumber;
});
</script>

<style></style>
