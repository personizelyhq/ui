<template>
  <DialogPortal :to="options.portalTo">
    <DialogOverlay
      class="fixed inset-0 z-50 bg-black/80 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0"
      @after-leave="$emit('hide')"
    />
    <DialogContent
      ref="contentRef"
      v-bind="forwarded"
      :class="
        cn(
          'fixed left-[50%] top-[50%] z-50 flex w-full max-h-[90dvh] max-w-xl flex-col gap-4 transform-[translate(-50%,-50%)] border bg-background p-6 shadow-lg duration-200 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[state=closed]:slide-out-to-left-1/2 data-[state=open]:slide-in-from-left-1/2 data-[state=closed]:slide-out-to-top-1/2 data-[state=open]:slide-in-from-top-1/2 sm:rounded-lg',
          props.class,
        )"
      @escape-key-down="onDismissAttempt"
      @pointer-down-outside="onDismissAttempt"
    >
      <slot />
    </DialogContent>
  </DialogPortal>
</template>

<script setup lang="ts">
import { type ComponentPublicInstance, type HTMLAttributes, computed, ref } from 'vue'
import {
  DialogContent,
  type DialogContentEmits,
  type DialogContentProps,
  DialogOverlay,
  DialogPortal,
  useForwardPropsEmits
} from 'reka-ui'
import { cn } from '@/utils/tailwind'
import { getOptions } from '@/options-provider'

const props = withDefaults(defineProps<DialogContentProps & {
  class?: HTMLAttributes['class'],
  persistent?: boolean
}>(), {
  persistent: false
})
const emits = defineEmits<DialogContentEmits & {
  hide: []
}>()
const options = getOptions()

const contentRef = ref<ComponentPublicInstance | null>(null)
let shakeAnimation: Animation | null = null

const shake = () => {
  const el = contentRef.value?.$el
  if (!(el instanceof HTMLElement) || typeof el.animate !== 'function') return
  if (window.matchMedia?.('(prefers-reduced-motion: reduce)').matches) return

  shakeAnimation?.cancel()
  shakeAnimation = el.animate([
    { transform: 'translate(-50%, -50%)' },
    { transform: 'translate(calc(-50% - 10px), -50%)', offset: 0.15 },
    { transform: 'translate(calc(-50% + 9px), -50%)', offset: 0.35 },
    { transform: 'translate(calc(-50% - 6px), -50%)', offset: 0.55 },
    { transform: 'translate(calc(-50% + 4px), -50%)', offset: 0.75 },
    { transform: 'translate(calc(-50% - 2px), -50%)', offset: 0.9 },
    { transform: 'translate(-50%, -50%)' }
  ], {
    duration: 400,
    easing: 'ease-in-out'
  })
}

const onDismissAttempt = (event: Event) => {
  if (!props.persistent) return

  event.preventDefault()
  shake()
}

const delegatedProps = computed(() => {
  const { class: _, persistent: __, ...delegated } = props

  return delegated
})

const forwarded = useForwardPropsEmits(delegatedProps, emits)
</script>
