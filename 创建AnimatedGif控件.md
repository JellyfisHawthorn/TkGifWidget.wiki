导入模块后，像创建其他控件一样创建模块中的AnimatedGif控件（实例化AnimatedGif类）

> AnimatedGif类继承自tkinter.Frame类

```python3
TkGifWidget.AnimatedGif(file_path=None, play_mode=CLICK, default_bg=None, bg_func=None, nogif_bg=None,
hover_func=None, play_end_func=None, loop=-1, master=None, **kwargs)
```

- file_path：GIF动图的文件路径。
- play_mode：动图的播放模式，有以下三种：
    - click：点击前显示背景图，点击后播放动图，再次点击重新显示背景图。
    - display：动图控件被映射时开始播放动图，取消映射时结束播放动图。
    - hover：当鼠标移动到动图控件上时播放动图，移出动图控件结束播放动图。
- default_bg：默认背景图，值为路径或Image对象。在没播放动图时显示的图片，默认使用动图的第一张图片。
- loop：GIF循环次数。值为0代表无限循环，值为None代表不循环，-1（默认）采取GIF动图的设置。
> 总播放次数=1+loop
- master：父控件。
- **kwargs：传入Frame控件的关键字参数。

示例：

[csae_1.py](https://github.com/JellyfisHawthorn/TkGifWidget/blob/main/docs/case/case_1.py)：
```python3
from tkinter import *
from TkGifWidget import *
root = Tk()

# 点击时触发
gif1 = AnimatedGif('../gif/example.gif', play_mode='click')
gif1.pack()
# 当鼠标悬浮在控件上时触发，同时更换背景图
gif2 = AnimatedGif('../gif/example.gif', play_mode=HOVER, default_bg='example_bg.png')
gif2.pack()
# 显示时自动播放，播放2次后停止，
gif3 = AnimatedGif('../gif/example.gif', play_mode=DISPLAY, loop=1)
gif3.pack()
# 通过修改Frame控件添加边框
gif4 = AnimatedGif('../gif/example.gif', DISPLAY, relief=SOLID, border=5)
gif4.pack()

root.mainloop()
```

结果：

![case_1.gif](https://github.com/JellyfisHawthorn/TkGifWidget/blob/main/docs/gif/case_1.gif)



