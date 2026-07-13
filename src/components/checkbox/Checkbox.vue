<script setup lang="ts">
import { computed } from 'vue'

export type CheckboxChecked = 'false' | 'true' | 'mixed'
export type CheckboxState = 'rest' | 'hover' | 'disabled' | 'focus'

const BORDER_PATH = 'M14.2082 2.5C14.6646 2.5 15.0447 2.49915 15.354 2.52442C15.6704 2.55028 15.9674 2.60675 16.2484 2.74984C16.6796 2.96955 17.0305 3.32043 17.2502 3.75163C17.3933 4.03258 17.4497 4.32956 17.4756 4.646C17.5009 4.95527 17.5 5.33544 17.5 5.79183V14.2082C17.5 14.6646 17.5009 15.0447 17.4756 15.354C17.4497 15.6704 17.3933 15.9674 17.2502 16.2484C17.0305 16.6796 16.6796 17.0305 16.2484 17.2502C15.9674 17.3933 15.6704 17.4497 15.354 17.4756C15.0447 17.5009 14.6646 17.5 14.2082 17.5H5.79183C5.33545 17.5 4.95527 17.5009 4.646 17.4756C4.32957 17.4497 4.03257 17.3933 3.75163 17.2502C3.32044 17.0305 2.96955 16.6796 2.74984 16.2484C2.60675 15.9674 2.55028 15.6704 2.52442 15.354C2.49915 15.0447 2.5 14.6646 2.5 14.2082V5.79183C2.5 5.33544 2.49915 4.95527 2.52442 4.646C2.55028 4.32956 2.60675 4.03258 2.74984 3.75163C2.96955 3.32043 3.32044 2.96955 3.75163 2.74984C4.03257 2.60675 4.32957 2.55028 4.646 2.52442C4.95527 2.49915 5.33545 2.5 5.79183 2.5H14.2082ZM5.79183 3.75C5.31483 3.75 4.99429 3.7502 4.74772 3.77035C4.50858 3.7899 4.3943 3.82549 4.31885 3.86394C4.12293 3.96379 3.96379 4.12293 3.86394 4.31885C3.82549 4.3943 3.7899 4.50857 3.77035 4.74772C3.7502 4.99429 3.75 5.31481 3.75 5.79183V14.2082C3.75 14.6852 3.7502 15.0057 3.77035 15.2523C3.7899 15.4914 3.82549 15.6057 3.86394 15.6812C3.96379 15.8771 4.12293 16.0362 4.31885 16.1361C4.3943 16.1745 4.50858 16.2101 4.74772 16.2297C4.99429 16.2498 5.31483 16.25 5.79183 16.25H14.2082C14.6852 16.25 15.0057 16.2498 15.2523 16.2297C15.4914 16.2101 15.6057 16.1745 15.6812 16.1361C15.8771 16.0362 16.0362 15.8771 16.1361 15.6812C16.1745 15.6057 16.2101 15.4914 16.2297 15.2523C16.2498 15.0057 16.25 14.6852 16.25 14.2082V5.79183C16.25 5.31481 16.2498 4.99429 16.2297 4.74772C16.2101 4.50856 16.1745 4.3943 16.1361 4.31885C16.0362 4.12293 15.8771 3.96379 15.6812 3.86394C15.6057 3.8255 15.4914 3.7899 15.2523 3.77035C15.0057 3.75021 14.6852 3.75 14.2082 3.75H5.79183Z'
const CHECKMARK_PATH = 'M12.1934 7.24711C12.471 6.93986 12.9456 6.91589 13.253 7.1934C13.5602 7.47099 13.5842 7.94559 13.3067 8.25297L9.24421 12.753C9.09496 12.9182 8.87978 13.008 8.65729 12.9991C8.43475 12.9901 8.22737 12.8829 8.09186 12.7061L6.65436 10.8311C6.4027 10.5024 6.4654 10.0312 6.79401 9.77933C7.12273 9.52767 7.59386 9.59037 7.84577 9.91898L8.73346 11.0782L12.1934 7.24711Z'
const INDETERMINATE_PATH = 'M13.5 9C14.0523 9 14.5 9.44772 14.5 10C14.5 10.5523 14.0523 11 13.5 11H6.5C5.94772 11 5.5 10.5523 5.5 10C5.5 9.44772 5.94772 9 6.5 9H13.5Z'

const props = withDefaults(defineProps<{
  modelValue?: CheckboxChecked
  state?: CheckboxState
  label?: string
  showLabel?: boolean
  showCaption?: boolean
  showInfoTip?: boolean
  showLeadingSlot?: boolean
  showTrailingSlot?: boolean
}>(), {
  modelValue: 'false',
  state: 'rest',
  label: 'Label',
  showLabel: true,
  showCaption: false,
  showInfoTip: false,
  showLeadingSlot: false,
  showTrailingSlot: false,
})

const emit = defineEmits<{
  'update:modelValue': [value: CheckboxChecked]
}>()

const isDisabled = computed(() => props.state === 'disabled')
const isFocus = computed(() => props.state === 'focus')

function toggle() {
  if (isDisabled.value) return
  const next: CheckboxChecked = props.modelValue === 'true' ? 'false'
    : props.modelValue === 'mixed' ? 'true'
    : 'true'
  emit('update:modelValue', next)
}

const svg = computed(() => {
  const s = props.state
  const c = props.modelValue
  const isChecked = c !== 'false'

  // ── fill rect ──────────────────────────────────────────────────────────────
  let fillColor = 'white'
  let fillOpacityAttr = ''
  if (s === 'disabled') {
    fillColor = 'black'
    fillOpacityAttr = '0.08'
  } else if (isChecked) {
    fillColor = s === 'hover' ? '#175878' : '#1A6D9E'
  }

  // ── border path ───────────────────────────────────────────────────────────
  let borderFill = 'black'
  let borderOpacity = '0.18'
  if (s === 'disabled') {
    borderOpacity = '0.12'
  } else if (isChecked) {
    borderFill = fillColor
    borderOpacity = '1'
  } else if (s === 'hover' || s === 'focus') {
    borderOpacity = '0.36'
  }

  // ── mark ───────────────────────────────────────────────────────────────────
  let markPath: 'check' | 'indeterminate' | null = null
  let markFill = 'white'
  let markOpacity = '1'

  if (c === 'true') {
    markPath = 'check'
    if (s === 'disabled') { markFill = 'black'; markOpacity = '0.26' }
  } else if (c === 'mixed') {
    markPath = 'indeterminate'
    if (s === 'disabled') { markFill = 'black'; markOpacity = '0.26' }
  } else if (c === 'false' && s === 'hover') {
    markPath = 'check'
    markFill = 'black'
    markOpacity = '0.26'
  }

  return { fillColor, fillOpacityAttr, borderFill, borderOpacity, markPath, markFill, markOpacity }
})
</script>

<template>
  <div
    class="checkbox"
    :class="[`checkbox--${state}`, { 'checkbox--disabled': isDisabled }]"
    role="checkbox"
    :aria-checked="modelValue === 'mixed' ? 'mixed' : modelValue === 'true'"
    :aria-disabled="isDisabled"
    :tabindex="isDisabled ? -1 : 0"
    @click="toggle"
    @keydown.space.prevent="toggle"
    @keydown.enter.prevent="toggle"
  >
    <div class="checkbox__label-row">
      <!-- Checkbox shape -->
      <div class="checkbox__shape">
        <svg
          width="20" height="20" viewBox="0 0 20 20" fill="none"
          xmlns="http://www.w3.org/2000/svg"
          overflow="visible"
          style="display: block;"
        >
          <defs v-if="isFocus">
            <filter id="focus-ring" x="0.5" y="0.5" width="19" height="19" filterUnits="userSpaceOnUse" color-interpolation-filters="sRGB">
              <feFlood flood-opacity="0" result="BackgroundImageFix"/>
              <feColorMatrix in="SourceAlpha" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 127 0" result="hardAlpha"/>
              <feMorphology radius="2" operator="dilate" in="SourceAlpha" result="effect1"/>
              <feOffset/>
              <feColorMatrix type="matrix" values="0 0 0 0 0.054902 0 0 0 0 0.623529 0 0 0 0 0.866667 0 0 0 0.4 0"/>
              <feBlend mode="normal" in2="BackgroundImageFix" result="effect1"/>
              <feBlend mode="normal" in="SourceGraphic" in2="effect1" result="shape"/>
            </filter>
          </defs>

          <!-- Fill rect (wrapped in filter group for focus state) -->
          <g :filter="isFocus ? 'url(#focus-ring)' : undefined">
            <rect
              x="2.5" y="2.5" width="15" height="15" rx="2.25"
              :fill="svg.fillColor"
              :fill-opacity="svg.fillOpacityAttr || undefined"
            />
          </g>

          <!-- Border (evenodd filled path) -->
          <path
            fill-rule="evenodd"
            clip-rule="evenodd"
            :d="BORDER_PATH"
            :fill="svg.borderFill"
            :fill-opacity="svg.borderOpacity"
          />

          <!-- Checkmark or indeterminate mark -->
          <path
            v-if="svg.markPath === 'check'"
            :d="CHECKMARK_PATH"
            :fill="svg.markFill"
            :fill-opacity="svg.markOpacity"
          />
          <path
            v-else-if="svg.markPath === 'indeterminate'"
            :d="INDETERMINATE_PATH"
            :fill="svg.markFill"
            :fill-opacity="svg.markOpacity"
          />
        </svg>
      </div>

      <!-- Label content -->
      <div v-if="showLabel" class="checkbox__label-content">
        <div v-if="showLeadingSlot" class="checkbox__leading-slot">
          <slot name="leading">
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M10 2C10.55 2 11 2.45 11 3V9H17C17.55 9 18 9.45 18 10C18 10.55 17.55 11 17 11H11V17C11 17.55 10.55 18 10 18C9.45 18 9 17.55 9 17V11H3C2.45 11 2 10.55 2 10C2 9.45 2.45 9 3 9H9V3C9 2.45 9.45 2 10 2Z" fill="#64748b"/>
            </svg>
          </slot>
        </div>

        <span class="checkbox__label-text" :class="{ 'checkbox__label-text--disabled': isDisabled }">
          {{ label }}
        </span>

        <div v-if="showInfoTip" class="checkbox__info-tip">
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
            <circle cx="8" cy="8" r="6.5" stroke="#64748b" stroke-width="1.25"/>
            <path d="M8 7.5V11M8 5.5V5" stroke="#64748b" stroke-width="1.25" stroke-linecap="round"/>
          </svg>
        </div>

        <div v-if="showTrailingSlot" class="checkbox__trailing-slot">
          <slot name="trailing">
            <span class="checkbox__badge" :class="{ 'checkbox__badge--disabled': isDisabled }">Badge</span>
          </slot>
        </div>
      </div>
    </div>

    <!-- Caption -->
    <div v-if="showCaption" class="checkbox__caption-group">
      <slot name="caption">
        <span class="checkbox__caption-text" :class="{ 'checkbox__caption-text--disabled': isDisabled }">Caption</span>
      </slot>
    </div>
  </div>
</template>

<style lang="scss" scoped>
@use '../../tokens/tokens.scss';

.checkbox {
  display: inline-flex;
  flex-direction: column;
  gap: 4px;
  align-items: flex-start;
  justify-content: center;
  min-height: 24px;
  cursor: pointer;
  user-select: none;
  outline: none;

  &--disabled {
    cursor: not-allowed;
    pointer-events: none;
  }
}

.checkbox__label-row {
  display: flex;
  gap: 8px;
  align-items: center;
}

.checkbox__shape {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
}

.checkbox__label-content {
  display: flex;
  gap: 4px;
  align-items: center;
}

.checkbox__leading-slot {
  display: flex;
  align-items: center;
  overflow: hidden;
  flex-shrink: 0;
}

.checkbox__label-text {
  font-family: var(--text-font-family);
  font-weight: var(--text-weight-regular);
  font-size: 14px;
  line-height: 20px;
  color: var(--color-input-text-value-rest);
  white-space: nowrap;

  &--disabled {
    color: var(--color-input-text-value-disabled);
  }
}

.checkbox__info-tip {
  display: flex;
  align-items: center;
  padding: 4px;
  border-radius: var(--radius-default);
  flex-shrink: 0;

  &:hover {
    background: rgba(0, 0, 0, 0.06);
  }
}

.checkbox__trailing-slot {
  display: flex;
  align-items: center;
  overflow: hidden;
  flex-shrink: 0;
}

.checkbox__badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 2px 3px;
  border-radius: 999px;
  border: 1px solid var(--pigment-primary-100);
  background: var(--pigment-primary-50);
  font-family: var(--text-font-family);
  font-weight: var(--text-weight-medium);
  font-size: 12px;
  line-height: 16px;
  color: var(--pigment-primary-800);
  white-space: nowrap;
  min-width: 20px;

  &--disabled {
    background: white;
    border-color: var(--color-input-border-disabled);
    color: var(--color-input-icon-disabled);
  }
}

.checkbox__caption-group {
  display: flex;
  align-items: center;
  padding-left: 28px;
}

.checkbox__caption-text {
  font-family: var(--text-font-family);
  font-weight: var(--text-weight-regular);
  font-size: 12px;
  line-height: 16px;
  color: var(--color-input-text-caption-rest);
  white-space: nowrap;

  &--disabled {
    color: var(--color-input-text-caption-disabled);
  }
}
</style>
