<script setup lang="ts">
  import { Chart } from 'chart.js'
  // @ts-ignore
  import isEqual from 'lodash/isEqual'
  import { onBeforeUnmount, onMounted, ref, shallowRef, watch } from 'vue'

  const props = defineProps({
    updateDateChange: {
      type: Boolean,
      default: false,
    },
    type: {
      type: String,
      default: 'bar',
    },
    data: {
      type: Object,
      required: true,
      default: () => ({
        labels: [],
        datasets: [],
      }),
    },
    options: {
      type: Object,
      default: () => ({}),
    },
  })

  const canvas = ref<HTMLCanvasElement | null>(null)
  const chartInstance = shallowRef<Chart | null>(null)

  onMounted(() => {
    if (!canvas.value) return
    chartInstance.value = new Chart(canvas.value, {
      // @ts-ignore
      type: props.type,
      // @ts-ignore
      data: props.data,
      options: props.options,
    })
  })

  watch(
    () => props.type,
    newType => {
      if (!chartInstance.value || !canvas.value) return

      // Destroy old chart
      chartInstance.value.destroy()

      // Recreate with full props
      chartInstance.value = new Chart(canvas.value, {
        // @ts-ignore
        type: newType.toLowerCase(),
        // @ts-ignore
        data: props.data,
        options: props.options,
      })
    },
    { deep: true },
  )

  watch(
    () => props.data,
    (newData, oldData) => {
      if (!chartInstance.value) return
      if (!isEqual(newData, oldData)) {
        // @ts-ignore
        chartInstance.value.data = newData
        chartInstance.value.update()
      }
    },
    { deep: props.updateDateChange },
  )

  watch(
    () => props.options,
    (newOptions, oldOptions) => {
      if (!chartInstance.value) return
      if (!isEqual(newOptions, oldOptions)) {
        chartInstance.value.options = newOptions
        chartInstance.value.update()
      }
    },
    { deep: props.updateDateChange },
  )

  onBeforeUnmount(() => {
    chartInstance?.value?.destroy()
  })
</script>

<template>
  <canvas ref="canvas" style="width: 100%; height: 100%;" />
</template>
