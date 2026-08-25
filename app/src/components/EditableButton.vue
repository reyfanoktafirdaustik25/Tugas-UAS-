<template>
  <div class="editable-button">
    <template v-if="!editing">
      <button
        :class="buttonClass"
        @click="handleClick"
        :disabled="disabled"
        type="button"
      >
        <slot name="icon"></slot>
        <span class="label">{{ currentLabel }}</span>
      </button>
      <button v-if="editable" class="edit-toggle" type="button" @click.stop="editing = true" aria-label="Edit label">✎</button>
    </template>

    <div v-else class="edit-mode">
      <input v-model="currentLabel" @keyup.enter="finishEdit" @blur="finishEdit" />
      <button type="button" @click="finishEdit">OK</button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  modelValue: { type: String, default: '' },
  editable: { type: Boolean, default: true },
  buttonClass: { type: [String, Object], default: '' },
  disabled: { type: Boolean, default: false }
})
const emit = defineEmits(["update:modelValue", "click"]) 

const editing = ref(false)
const currentLabel = ref(props.modelValue)

watch(() => props.modelValue, (v) => { currentLabel.value = v })

function handleClick(e) {
  emit('click', e)
}

function finishEdit() {
  editing.value = false
  emit('update:modelValue', currentLabel.value)
}
</script>

<style scoped>
.editable-button { display: inline-flex; align-items: center; }
.editable-button .edit-toggle { margin-left: 8px; background: transparent; border: none; cursor: pointer; color: rgba(0,0,0,0.6); }
.editable-button .edit-mode { display: inline-flex; gap: 8px; align-items: center; }
.editable-button input { padding: 6px 8px; border-radius: 6px; border: 1px solid #ccc; }
.editable-button button[disabled] { opacity: 0.6; cursor: not-allowed; }
</style>