<template>
  <Drawer
    v-model:open="open"
    title="Edit settings"
    description="Pressing Escape or clicking outside asks for confirmation when there are unsaved changes."
    @escape-key-down="onDismissAttempt"
    @pointer-down-outside="onDismissAttempt"
  >
    <template #trigger>
      <Button>Open guarded drawer</Button>
    </template>

    <div class="flex flex-col gap-3">
      <Input v-model="value" placeholder="Type something to make the drawer dirty..." />
      <p class="text-xs text-muted-foreground">
        Dirty: {{ dirty ? 'yes' : 'no' }}. Explicit Close / X buttons always close immediately.
      </p>
    </div>

    <template #footer>
      <Button variant="secondary" @click="open = false">
        Close
      </Button>
      <Button :disabled="!dirty" @click="save">
        Save
      </Button>
    </template>
  </Drawer>
  <AlertDialogProvider />
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import { Button } from '@/components/ui/button'
import { Drawer } from '@/components/ui/drawer'
import { Input } from '@/components/ui/input'
import { AlertDialogProvider, useAlertDialog } from '@/components/ui/alert-dialog'

const open = ref(false)
const saved = ref('')
const value = ref('')
const dirty = computed(() => value.value !== saved.value)

const { confirm } = useAlertDialog()

const onDismissAttempt = (event: Event) => {
  if (!dirty.value) return

  event.preventDefault()
  confirm({
    title: 'Unsaved changes',
    description: 'You have unsaved changes. Are you sure you want to discard them?',
    confirmText: 'Discard',
    cancelText: 'Cancel',
    onConfirm: () => {
      value.value = saved.value
      open.value = false
    }
  })
}

const save = () => {
  saved.value = value.value
  open.value = false
}
</script>
