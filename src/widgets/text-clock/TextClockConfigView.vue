<script lang="ts" setup>
import { SystemApi } from '@widget-js/core'
import { WidgetConfigOption, useWidget, useWidgetStorage } from '@widget-js/vue3'

const { widgetParams } = useWidget()
const font = useWidgetStorage('font', 'FiraCode')

const widgetConfigOption = new WidgetConfigOption({
  custom: true,
  theme: {
    backgroundColor: true,
    borderRadius: true,
    fontSize: [12, 30],
    color: true,
  },
})
</script>

<template>
  <widget-edit-dialog
    :widget-params="widgetParams"
    :option="widgetConfigOption"
    custom
  >
    <template #custom>
      <el-form-item label="字体" prop="font">
        <WidgetFontSelector v-model="font" />
      </el-form-item>
    </template>
  </widget-edit-dialog>
</template>

<style scoped></style>
