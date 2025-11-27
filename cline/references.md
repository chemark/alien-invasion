# 参考资源

本文件收集项目相关的参考链接、关键词、工具等。

---

## 游戏素材资源

### OpenGameArt
- **网址**: https://opengameart.org/
- **描述**: 免费的游戏素材网站
- **用途**: 提供游戏图片、音效、音乐等资源
- **许可**: 多种开源许可证（使用前请查看具体资源的许可）

---

## 开发工具

### macOS 系统工具
1. **sips** - 图片处理命令行工具
   - 格式转换
   - 尺寸调整
   - 图片属性查看

2. **ImageMagick** - 强大的图片处理工具
   - 安装: `brew install imagemagick`
   - 背景色替换
   - 图片合成和特效

### Python 库
1. **Pygame** - 游戏开发库
   - 官网: https://www.pygame.org/
   - 用途: 2D 游戏开发

2. **PIL/Pillow** - 图片处理库
   - 安装: `pip install Pillow`
   - 用途: 图片读取、编辑、保存

3. **NumPy** - 数值计算库
   - 安装: `pip install numpy`
   - 用途: 数组操作、图片数据处理

---

## 相关文档

### 学习资源
- **Python编程_从入门到实践_第3版** - 项目参考书籍
  - 作者: 埃里克·马瑟斯 (Eric Matthes)
  - 内容: Python 基础、项目实战（包括外星人入侵游戏）

---

## 命令速查

### Git 常用命令
```bash
git status              # 查看状态
git add <file>         # 添加文件
git commit -m "msg"    # 提交更改
git log                # 查看历史
git rm <file>          # 删除文件
```

### sips 常用命令
```bash
sips -g all <file>                        # 查看图片信息
sips -s format bmp <input> --out <output> # 格式转换
sips -z <height> <width> <input> --out <output>  # 调整尺寸
```

### ImageMagick 常用命令
```bash
convert <input> -fuzz 30% -fill '#E6E6E6' -opaque '#FFFFFF' <output>  # 替换颜色
convert <input> -transparent '#FFFFFF' <output>                       # 设置透明
convert <input> -resize 60x48 <output>                               # 调整尺寸
```

---

*最后更新: 2025/11/28 上午2:06*
