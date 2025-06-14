`hover_func`参数可以在播放模式为hover时，指定点击控件后执行的函数。

此参数的值是一个函数对象，在hover播放模式下点击控件会调用此函数并传入AnimatedGif控件作为位置参数。

值如果是None（默认）或播放模式不是hover时，此参数无效果。

示例：

[case_2.py](https://github.com/JellyfisHawthorn/TkGifWidget/blob/main/docs/case/case_2.py)：
```python3
from tkinter import *
from TkGifWidget import *
root = Tk()

# 在点击控件后删除控件
gif = AnimatedGif('../gif/example.gif', play_mode=HOVER, hover_func=lambda x: x.destroy())
gif.pack()

root.mainloop()
```

结果：

![case_2.gif](https://github.com/JellyfisHawthorn/TkGifWidget/blob/main/docs/gif/case_2.gif)