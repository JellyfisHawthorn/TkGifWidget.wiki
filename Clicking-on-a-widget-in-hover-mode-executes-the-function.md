The `hover_func` parameter allows you to specify a function to be executed after clicking the widget when the playback mode is hover.

value is a function that is executed when the play_mode is hover and the GIF widget is clicked. 

The AnimatedGif widget will be passed as a parameter to this function.

If the value is None (the default), or the play_mode is not hover, the function has no effect.

Example:

[case_2.py](https://github.com/JellyfisHawthorn/TkGifWidget/blob/main/docs/case/case_2.py)：
```python3
from tkinter import *
from TkGifWidget import *
root = Tk()

# Delete the widget after clicking on it
gif = AnimatedGif('../gif/example.gif', play_mode=HOVER, hover_func=lambda x: x.destroy())
gif.pack()

root.mainloop()
```

Result:

![case_2.gif](https://github.com/JellyfisHawthorn/TkGifWidget/blob/main/docs/gif/case_2.gif)