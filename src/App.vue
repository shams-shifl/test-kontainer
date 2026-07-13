<script setup lang="ts">
import { ref } from 'vue'
import Checkbox from './components/checkbox/Checkbox.vue'
import type { CheckboxChecked } from './components/checkbox/Checkbox.vue'

const checked = ref<CheckboxChecked>('false')
</script>

<template>
  <div class="app">
    <header class="app-header">
      <h1>Component Library</h1>
      <p>Run <code>pnpm story:dev</code> to open the full interactive playground.</p>
    </header>
    <main class="app-main">
      <section class="component-section">
        <h2>Checkbox</h2>
        <div class="demo-row">
          <Checkbox v-model="checked" label="Interactive checkbox" show-caption />
          <span class="value-display">value: {{ checked }}</span>
        </div>
      </section>
    </main>
  </div>
</template>

<style lang="scss">
@use './tokens/tokens.scss';

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: var(--text-font-family, 'Inter', sans-serif);
  background: #f8fafc;
  color: #0f172a;
}

.app {
  max-width: 960px;
  margin: 0 auto;
  padding: 32px 24px;
}

.app-header {
  margin-bottom: 48px;

  h1 {
    font-size: 24px;
    font-weight: 600;
    margin-bottom: 8px;
  }

  p {
    font-size: 14px;
    color: #64748b;
  }

  code {
    background: #f1f5f9;
    padding: 2px 6px;
    border-radius: 4px;
    font-family: monospace;
    font-size: 13px;
  }
}

.component-section {
  h2 {
    font-size: 18px;
    font-weight: 600;
    margin-bottom: 16px;
    padding-bottom: 8px;
    border-bottom: 1px solid #e2e8f0;
  }
}

.demo-row {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 24px;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
}

.value-display {
  font-family: monospace;
  font-size: 12px;
  color: #64748b;
  background: #f1f5f9;
  padding: 2px 8px;
  border-radius: 4px;
}
</style>
