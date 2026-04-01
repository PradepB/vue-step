<template>
  <div class="step" :class="{ 'step--active': isActive, 'step--last': isLast }">
    <div v-if="!isLast" class="step__connector" />

    <div class="step__track">
      <button class="step__dot" :class="{ 'step__dot--active': isActive }" @click="$emit('activate')"
        :aria-pressed="isActive" :aria-label="`Activate step: ${title}`">
        <span v-if="isActive" class="step__dot-inner" />
      </button>
    </div>

    <div class="step__body">
      <div class="step__header" @click="$emit('activate')">

        <h3 class="step__title">{{ title }}</h3>

        <span class="step__icon" v-if="isActive && icon">
          <svg v-if="icon === 'group'" width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
            <path d="M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 
              5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 
              1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z" />
          </svg>
          <span class="step__subtitle" v-if="subtitle">{{ subtitle }}</span>
        </span>
      </div>

      <div class="step__content" :style="isActive ? { height: contentHeight + 'px' } : { height: '0px' }">
        <div class="step__content-inner" ref="contentInner">
          <slot>
            <div class="step__placeholder" />

          </slot>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

interface Props {
  title: string;
  subtitle?: string;
  icon?: 'group' | 'user' | null;
  isActive: boolean;
  isLast?: boolean;
  contentHeight: number;
}

defineProps<Props>();
defineEmits<{ activate: []; }>();

</script>

<style lang="scss" scoped>
@use 'sass:color';

$color-accent: #4caf82;
$color-text: #ffffff;
$color-muted: #888888;
$color-connector: #3d3d3d;
$dot-size: 18px;
$line-width: 2px;
$transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);

.step {
  display: grid;
  grid-template-columns: $dot-size 1fr;
  column-gap: 16px;
  position: relative;

  &__track {
    display: flex;
    flex-direction: column;
    align-items: center;
    position: relative;
  }

  &__connector {
    position: absolute;
    left: calc($dot-size / 2 - $line-width / 2);
    top: $dot-size;
    bottom: 7px;
    width: $line-width;
    background: $color-connector;
    margin-bottom: -24px;
  }

  &__dot {
    width: $dot-size;
    height: $dot-size;
    border-radius: 50%;
    background: #4a4a4a;
    border: none;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    transition: background $transition, box-shadow $transition;
    position: relative;
    z-index: 1;

    &:focus-visible {
      outline: 2px solid $color-accent;
      outline-offset: 2px;
    }

    &--active {
      background: $color-accent;
      box-shadow: 0 0 0 4px rgba($color-accent, 0.2);
    }
  }

  &__dot-inner {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #fff;
    display: block;
  }

  &__body {
    padding-bottom: 24px;
    min-width: 0;
  }

  &__header {
    display: flex;
    flex-direction: column;
    gap: 6px;
    cursor: pointer;
    user-select: none;
    padding: 0 0 12px 0;
    margin-top: -1px;

    &:hover .step__title {
      color: rgba($color-text, 0.85);
    }
  }

  &__icon {
    color: $color-text;
    display: flex;
    align-items: center;
    flex-shrink: 0;
  }

  &__subtitle {
    font-size: 13px;
    color: $color-muted;
    letter-spacing: 0.01em;
    margin-left: 10px;
  }

  &__title {
    font-size: 13px;
    font-weight: 600;
    color: $color-muted;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    transition: color $transition;
  }

  &__content {
    overflow: hidden;
    transition: height $transition;
  }

  &__content-inner {
    padding-bottom: 4px;
  }

  &--active {
    .step__title {
      color: $color-text;
    }
  }

  &--last {
    .step__body {
      padding-bottom: 0;
    }
  }
}

.step__placeholder {
  background: #2e2e2e;
}
</style>
