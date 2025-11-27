# 图片尺寸裁剪任务

## 任务描述
将 `images/long.bmp` 的尺寸裁剪成与 `images/ship.bmp` 相同的大小。

## 目标
- 源文件: `images/long.bmp` (1536 x 1024)
- 目标尺寸: `images/ship.bmp` 的尺寸

## 工具
使用 macOS 自带的 sips 工具进行图片尺寸调整。

## 状态跟踪
- [x] 检查目标文件尺寸 (ship.bmp) - 60 x 48 像素
- [x] 检查源文件尺寸 (long.bmp) - 1536 x 1024 像素
- [x] 使用sips工具裁剪图片尺寸
- [x] 验证裁剪结果 - 成功裁剪为 60 x 48 像素
