<script setup lang="ts">
import { reactive } from 'vue'
import Checkbox from './Checkbox.vue'
import type { CheckboxChecked, CheckboxState } from './Checkbox.vue'

const playground = reactive({
  modelValue: 'false' as CheckboxChecked,
  checkboxState: 'rest' as CheckboxState,
  label: 'Label',
  showLabel: true,
  showCaption: false,
  showInfoTip: false,
  showLeadingSlot: false,
  showTrailingSlot: false,
})

const interactive = reactive({
  checked1: 'false' as CheckboxChecked,
  checked2: 'true' as CheckboxChecked,
  checked3: 'true' as CheckboxChecked,
})
</script>

<template>
  <Story title="Inputs/Checkbox" icon="carbon:checkbox">
    <!-- Playground: all props controllable -->
    <Variant title="Playground">
      <template #controls>
        <HstSelect
          v-model="playground.modelValue"
          title="checked"
          :options="[
            { label: 'false (unchecked)', value: 'false' },
            { label: 'true (checked)', value: 'true' },
            { label: 'mixed (indeterminate)', value: 'mixed' },
          ]"
        />
        <HstSelect
          v-model="playground.checkboxState"
          title="state"
          :options="[
            { label: 'rest', value: 'rest' },
            { label: 'hover', value: 'hover' },
            { label: 'disabled', value: 'disabled' },
            { label: 'focus', value: 'focus' },
          ]"
        />
        <HstText v-model="playground.label" title="label" />
        <HstCheckbox v-model="playground.showLabel" title="showLabel" />
        <HstCheckbox v-model="playground.showCaption" title="showCaption" />
        <HstCheckbox v-model="playground.showInfoTip" title="showInfoTip" />
        <HstCheckbox v-model="playground.showLeadingSlot" title="showLeadingSlot" />
        <HstCheckbox v-model="playground.showTrailingSlot" title="showTrailingSlot" />
      </template>

      <div class="story-canvas">
        <Checkbox
          v-model="playground.modelValue"
          :state="playground.checkboxState"
          :label="playground.label"
          :show-label="playground.showLabel"
          :show-caption="playground.showCaption"
          :show-info-tip="playground.showInfoTip"
          :show-leading-slot="playground.showLeadingSlot"
          :show-trailing-slot="playground.showTrailingSlot"
        />
      </div>
    </Variant>

    <!-- All state × checked combinations -->
    <Variant title="All States">
      <div class="story-grid">
        <template v-for="s in (['rest', 'hover', 'focus', 'disabled'] as CheckboxState[])" :key="s">
          <template v-for="c in (['false', 'true', 'mixed'] as CheckboxChecked[])" :key="c">
            <div class="story-cell">
              <span class="story-label">{{ s }} / {{ c }}</span>
              <Checkbox :model-value="c" :state="s" label="Label" />
            </div>
          </template>
        </template>
      </div>
    </Variant>

    <!-- Caption slot -->
    <Variant title="With Caption">
      <div class="story-row">
        <Checkbox model-value="false" label="Unchecked" show-caption />
        <Checkbox model-value="true" label="Checked" show-caption />
        <Checkbox model-value="mixed" label="Indeterminate" show-caption />
        <Checkbox model-value="false" label="Disabled" state="disabled" show-caption />
      </div>
    </Variant>

    <!-- Optional slots -->
    <Variant title="With Slots">
      <div class="story-row">
        <Checkbox model-value="false" label="Leading icon" show-leading-slot />
        <Checkbox model-value="true" label="With badge" show-trailing-slot />
        <Checkbox model-value="false" label="Info tip" show-info-tip />
        <Checkbox model-value="true" label="All extras" show-leading-slot show-trailing-slot show-info-tip show-caption />
      </div>
    </Variant>

    <!-- Clickable interactive demo -->
    <Variant title="Interactive">
      <div class="story-row">
        <Checkbox v-model="interactive.checked1" label="Option A" show-caption />
        <Checkbox v-model="interactive.checked2" label="Option B" />
        <Checkbox v-model="interactive.checked3" label="Option C (disabled)" state="disabled" />
      </div>
    </Variant>
  </Story>
</template>

<style scoped>
.story-canvas {
  padding: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100px;
}

.story-row {
  padding: 32px;
  display: flex;
  gap: 32px;
  flex-wrap: wrap;
  align-items: flex-start;
}

.story-grid {
  padding: 32px;
  display: grid;
  grid-template-columns: repeat(3, auto);
  gap: 24px 48px;
  align-items: start;
}

.story-cell {
  display: flex;
  flex-direction: column;
  gap: 6px;
  align-items: flex-start;
}

.story-label {
  font-size: 10px;
  color: #94a3b8;
  font-family: monospace;
}
</style>
