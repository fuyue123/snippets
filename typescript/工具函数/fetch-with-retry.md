---
title: "带重试机制的 Fetch"
language: typescript
tags: [网络请求, 工具函数, 异步]
author: 测试用户
created: 2026-05-06
---
```typescript
/**
 * 带指数退避重试机制的 HTTP 请求
 * @param url 请求地址
 * @param options Fetch 选项
 * @param maxRetries 最大重试次数
 * @returns Response 对象
 */
export async function fetchWithRetry(
  url: string,
  options?: RequestInit,
  maxRetries: number = 3
): Promise<Response> {
  let lastError: Error | null = null

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, options)
      if (response.ok) return response

      if (response.status >= 500 && attempt < maxRetries) {
        const delay = Math.min(1000 * 2 ** attempt, 10000)
        await new Promise(r => setTimeout(r, delay))
        continue
      }

      throw new Error(`HTTP ${response.status}: ${response.statusText}`)
    } catch (error) {
      lastError = error as Error
      if (attempt < maxRetries) {
        const delay = Math.min(1000 * 2 ** attempt, 10000)
        await new Promise(r => setTimeout(r, delay))
      }
    }
  }

  throw lastError ?? new Error('请求失败')
}

// 使用示例
const res = await fetchWithRetry('https://api.example.com/data', {
  method: 'GET',
}, 5)
```
