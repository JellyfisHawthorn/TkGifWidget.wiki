The `play_end_func` parameter allows you to specify the function to be executed at the end of the GIF playback.

The callback is passed two positional parameters: the AnimatedGif widget and whether the loop will continue (boolean).

Example:

[case_4.py](https://github.com/JellyfisHawthorn/TkGifWidget/blob/main/docs/case/case_4.py):
```python3
# If the GIF will continue to loop after each end of playback, turn the border of the widget red for 300ms, otherwise delete the GIF widget.
from tkinter import *
from TkGifWidget import *
root = Tk()


def func(_gif, is_continue):
    if is_continue:
        _gif.configure(bg='red')
        _gif.after(300, lambda: _gif.configure(bg='green'))
    else:
        _gif.destroy()


# Play the GIF for 5 times, and call the func after each end of playback.
gif = AnimatedGif(
    '../gif/Line_LtoR.gif',
    play_mode=CLICK,
    play_end_func=func,
    loop=4,
    bd=3,
    bg='green'
)
gif.pack()

root.mainloop()
```

Result:

![case_4.gif](https://github.com/JellyfisHawthorn/TkGifWidget/blob/main/docs/gif/case_4.gif)