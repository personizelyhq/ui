<template>
  <Dialog
    v-model:open="open"
    title="Edit profile"
    description="Clicking outside or pressing Escape shakes the dialog instead of closing it when persistent is enabled."
    :persistent="dirty"
    @hide="reset"
  >
    <template #trigger>
      <Button>Show persistent dialog</Button>
    </template>

    <Input v-model="name" placeholder="Type something to make it dirty" />
    <p class="mt-2 text-xs text-muted-foreground">
      Try to edit the value and press Esc or click outside the dialog.
    </p>

    <template #footer>
      <Button variant="secondary" @click="open = false">
        Close
      </Button>
      <Button :disabled="!dirty" @click="save">
        Save
      </Button>
    </template>
  </Dialog>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import { Dialog } from '@/components/ui/dialog'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'

const open = ref(false)
const initial = ref('John')
const name = ref(initial.value)
const dirty = computed(() => name.value !== initial.value)

const reset = () => {
  name.value = initial.value
}

const save = () => {
  initial.value = name.value
  open.value = false
}
</script>
