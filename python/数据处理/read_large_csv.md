---
title: "Pandas 读取大文件分块处理"
language: python
tags: [数据处理, Pandas, 性能优化]
author: 测试用户
created: 2026-05-07
---
```python
import pandas as pd
from typing import Callable, Iterator


def process_large_csv(
    file_path: str,
    chunk_size: int = 100_000,
    callback: Callable[[pd.DataFrame, int], None] | None = None,
) -> Iterator[pd.DataFrame]:
    """
    分块读取大 CSV 文件，避免内存溢出
    
    Args:
        file_path: CSV 文件路径
        chunk_size: 每块行数
        callback: 每块处理后的回调函数，接收 (DataFrame, 块号)
    
    Yields:
        处理后的 DataFrame
    """
    reader = pd.read_csv(file_path, chunksize=chunk_size)
    
    for chunk_num, chunk in enumerate(reader, start=1):
        # 在这里添加你的数据处理逻辑
        chunk = chunk.dropna(how='all')  # 示例：删除全空行
        
        if callback:
            callback(chunk, chunk_num)
            
        yield chunk


# 使用示例
def save_chunk(df: pd.DataFrame, num: int) -> None:
    df.to_parquet(f'chunk_{num:04d}.parquet')
    print(f'块 {num} 已保存，共 {len(df)} 行')


for result in process_large_csv('large_data.csv', callback=save_chunk):
    pass
```
