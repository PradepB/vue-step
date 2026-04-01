<template>
  <div class="stepper">
    <Step v-for="(step, index) in steps" :key="step.id" :title="step.title" :subtitle="step.subtitle"
      :icon="step.icon" :is-active="activeStepId === step.id" :is-last="index === steps.length - 1"
      :content-height="step.contentHeight" @activate="setActive(step.id)">
      <div class="stepper__slot-content" :style="{ height: step.contentHeight + 'px' }">

        <textarea class="stepper__textarea" :placeholder="`Content for ${step.title}`" />
      </div>
    </Step>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import Step from './Step.vue';

interface Steps {
  id: string;
  title: string;
  subtitle?: string;
  icon?: 'group' | 'user' | null;
  contentHeight: number;
}

const steps: Steps[] = [
  {
    id: 'draft',
    title: 'Draft',
    subtitle: 'Pre execution',
    icon: 'group',
    contentHeight: 140,
  },
  {
    id: 'approved',
    title: 'Approved',
    subtitle: 'Pre execution',
    icon: 'group',
    contentHeight: 80,
  },
  {
    id: 'active',
    title: 'Active',
    contentHeight: 200,
  },
  {
    id: 'completed',
    title: 'Completed',
    contentHeight: 100,
  },
];

const activeStepId = ref<string>(steps[0].id);

function setActive(id: string): void {
  activeStepId.value = id;
}
</script>

<style lang="scss" scoped>
.stepper {
  display: flex;
  flex-direction: column;
  width: 100%;
}

.stepper__slot-content {
  background: #2e2e2e;
  border-radius: 8px;
  width: 100%;
}

.stepper__textarea {
  width: 100%;
  height: 100%;
  background: transparent;
  border: none;
  color: #fff;
  padding: 8px;
  box-sizing: border-box;
  resize: none;

  &:focus {
    outline: none;
  }

  &::placeholder {
    color: #888;
  }
}
</style>
