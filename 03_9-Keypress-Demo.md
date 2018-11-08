```python
import numpy as np
import matplotlib.pyplot as plt

def press(event):
    print('press', event.key)
    if event.key == 'n':
        line0.set_xdata(np.random.rand(100))
        line0.set_ydata(np.random.rand(100))
        fig.canvas.draw()

fig, ax = plt.subplots()
fig.canvas.mpl_connect('key_press_event', press)
line0, = ax.plot(np.random.rand(100), np.random.rand(100), 'k.')
plt.show()
```