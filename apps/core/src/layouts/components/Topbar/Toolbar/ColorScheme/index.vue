<script setup lang="ts">
defineOptions({
  name: 'ToolbarColorScheme',
})

const appSettingsStore = useAppSettingsStore()
let latestTransitionId = 0

function toggleColorScheme(event: MouseEvent) {
  if (!document.startViewTransition || window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    appSettingsStore.currentColorScheme && appSettingsStore.setColorScheme(appSettingsStore.currentColorScheme === 'dark'
      ? 'light'
      : 'dark')
    return
  }
  const target = event.currentTarget as HTMLElement
  const { left, top, width, height } = target.getBoundingClientRect()
  const x = left + width / 2
  const y = top + height / 2
  const endRadius = Math.hypot(
    Math.max(x, innerWidth - x),
    Math.max(y, innerHeight - y),
  )
  const ratioX = (100 * x) / innerWidth
  const ratioY = (100 * y) / innerHeight
  const referR = Math.hypot(innerWidth, innerHeight) / Math.SQRT2
  const ratioR = (100 * endRadius) / referR
  const transitionId = ++latestTransitionId
  const root = document.documentElement
  // 在快照生成前确定动画方向和裁剪范围，避免 ready 后启动动画造成闪烁。
  root.dataset.themeTransition = appSettingsStore.currentColorScheme === 'dark'
    ? 'to-light'
    : 'to-dark'
  root.style.setProperty('--theme-transition-x', `${ratioX}%`)
  root.style.setProperty('--theme-transition-y', `${ratioY}%`)
  root.style.setProperty('--theme-transition-radius', `${ratioR}%`)
  const transition = document.startViewTransition(async () => {
    appSettingsStore.currentColorScheme && appSettingsStore.setColorScheme(appSettingsStore.currentColorScheme === 'dark'
      ? 'light'
      : 'dark')
    await nextTick()
  })
  const cleanup = () => {
    if (transitionId !== latestTransitionId) {
      return
    }
    delete root.dataset.themeTransition
    root.style.removeProperty('--theme-transition-x')
    root.style.removeProperty('--theme-transition-y')
    root.style.removeProperty('--theme-transition-radius')
  }
  void transition.finished.then(cleanup, cleanup)
}
</script>

<template>
  <FaButton variant="ghost" size="icon-sm" @click="toggleColorScheme">
    <FaIcon
      :name="{
        light: 'i-ri:sun-line',
        dark: 'i-ri:moon-line',
      }[appSettingsStore.currentColorScheme!]" class="size-4"
    />
  </FaButton>
</template>
