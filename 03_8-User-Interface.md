```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider

# 곡선 정의
def shape(phi, a, b, m, n1, n2, n3):
    theta = 0.25 * m * phi
    cos = np.fabs(np.cos(theta) / a) ** n2
    sin = np.fabs(np.sin(theta) / b) ** n3
    r = (cos + sin) ** (- 1.0 / n1)
    r /= np.max(r)
    return r

# 곡선의 초기값 정의
phi = np.linspace(0, 2*np.pi, 1024)
m_init = 3
n1_init = 2
n2_init = 18
n3_init = 18

# 플롯과 슬라이더 위치 정의
fig = plt.figure()
ax = fig.add_subplot(111, polar = True)

ax_m  = plt.axes([0.05, 0.05, 0.25, 0.025])
ax_n1 = plt.axes([0.05, 0.10, 0.25, 0.025])
ax_n2 = plt.axes([0.70, 0.05, 0.25, 0.025])
ax_n3 = plt.axes([0.70, 0.10, 0.25, 0.025])

slider_m  = Slider(ax_m , 'm ', 1  , 20, valinit = m_init)
slider_n1 = Slider(ax_n1, 'n1', 0.1, 20, valinit = n1_init)
slider_n2 = Slider(ax_n2, 'n2', 0.1, 20, valinit = n2_init)
slider_n3 = Slider(ax_n3, 'n3', 0.1, 20, valinit = n3_init)

# 곡선 렌더링
r = shape(phi, 1, 1, m_init, n1_init, n2_init, n3_init)
lines, = ax.plot(phi, r, lw = 3.)

# 슬라이더 수정 시 수행할 일 지정
def update(val):
    r = shape(phi, 1, 1, np.floor(slider_m.val), slider_n1.val, slider_n2.val, slider_n3.val)
    lines.set_ydata(r)
    fig.canvas.draw_idle()

slider_n1.on_changed(update)
slider_n2.on_changed(update)
slider_n3.on_changed(update)
slider_m.on_changed(update)

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-8-01.png)