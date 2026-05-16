---
title: "防抖函数"
language: typescript
tags: [工具函数, 性能优化, 异步]
author: 测试用户
created: 2026-05-06
---
```typescript
/**
 * 防抖函数 - 在指定延迟时间内只执行最后一次调用
 * @param fn 要执行的函数
 * @param delay 延迟时间（毫秒）
 * @returns 防抖后的函数
 */
export function debounce<T extends (...args: any[]) => any>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timer: ReturnType<typeof setTimeout> | null = null

  return (...args: Parameters<T>) => {
    if (timer) clearTimeout(timer)
    timer = setTimeout(() => {
      fn(...args)
      timer = null
    }, delay)
  }
}

// 使用示例
const handleResize = debounce(() => {
  console.log('窗口大小已调整')
}, 300)

window.addEventListener('resize', handleResize)
```
