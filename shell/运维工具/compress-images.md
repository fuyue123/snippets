---
title: "批量压缩图片"
language: shell
tags: [图片, 批量处理, 运维工具]
author: 测试用户
created: 2026-05-07
---
```bash
#!/bin/bash
# 使用 cwebp 批量压缩目录下的所有 PNG/JPG 图片
# 需要安装: brew install webp (macOS) 或 apt install webp (Ubuntu)

INPUT_DIR="${1:-.}"
QUALITY="${2:-80}"
OUTPUT_DIR="${INPUT_DIR}/compressed"

mkdir -p "$OUTPUT_DIR"

count=0
total_size=0
compressed_size=0

find "$INPUT_DIR" -maxdepth 1 -type f \( -name "*.png" -o -name "*.jpg" -o -name "*.jpeg" \) | while read -r img; do
  filename=$(basename "$img")
  output="${OUTPUT_DIR}/${filename%.*}.webp"
  
  cwebp -q "$QUALITY" "$img" -o "$output" >/dev/null 2>&1
  
  if [ $? -eq 0 ]; then
    original=$(stat -f%z "$img" 2>/dev/null || stat -c%s "$img" 2>/dev/null)
    compressed=$(stat -f%z "$output" 2>/dev/null || stat -c%s "$output" 2>/dev/null)
    
    total_size=$((total_size + original))
    compressed_size=$((compressed_size + compressed))
    count=$((count + 1))
    
    echo "✓ ${filename} -> ${filename%.*}.webp (压缩比: $(( (original - compressed) * 100 / original ))%)"
  fi
done

echo ""
echo "处理完成: ${count} 张图片"
echo "原始大小: $((total_size / 1024 / 1024)) MB"
echo "压缩后大小: $((compressed_size / 1024 / 1024)) MB"
```
