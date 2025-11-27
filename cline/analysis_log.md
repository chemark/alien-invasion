# Alien Invasion 背景颜色问题分析

## 问题描述
用户设置了 `self.bg_color = (0, 0, 255)` (蓝色)，但程序运行显示灰色背景。

## 原因分析
在 `_update_screen()` 方法中，实际使用的是：
```python
self.screen.fill(self.settings.bg_color)
```

而在 `settings.py` 中，`bg_color` 被设置为：
```python
self.bg_color = (230, 230, 230)
```

这是一个浅灰色 (接近白色的灰色)，所以程序显示灰色背景。

## 根本原因
虽然你在 `AlienInvasion` 类中设置了 `self.bg_color = (0, 0, 255)` (蓝色)，但这个变量在 `_update_screen()` 方法中从未被使用。实际使用的是 `self.settings.bg_color`，也就是 `Settings` 类中的浅灰色值。

## 总结
- 你设置的蓝色背景: `self.bg_color = (0, 0, 255)` ← 未被使用
