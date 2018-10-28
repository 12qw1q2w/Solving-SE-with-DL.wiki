```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Slider

# 곡선 정의
def curve(x0, y0, v, theta, g, N=100):
    theta = np.deg2rad(theta)
    vx, vy = v * np.cos(theta), v * np.sin(theta)
    tmax = (vy + np.sqrt(vy**2 + 2*g*y0)) / g
    t = np.linspace(0, tmax, N)
    x = x0 + vx*t
    y = y0 + vy*t - g*t**2 / 2
    return x, y

# 곡선의 초기값 정의
y0_init    = 0
v_init     = 20
theta_init = 60
g_init     = 9.8

fig = plt.figure(figsize=(6.4, 7.2))

# 화면 분할
grid_size = [9, 1]
grid = plt.subplot2grid(grid_size, (0, 0), rowspan = 8)

# 축의 범위 설정
plt.xlim(0, 100)
plt.ylim(-20, 80)

# 슬라이더 위치
sp_y0    = plt.axes([0.1, 0.10, 0.25, 0.025])
sp_g     = plt.axes([0.1, 0.05, 0.25, 0.025])
sp_v     = plt.axes([0.6, 0.10, 0.25, 0.025])
sp_theta = plt.axes([0.6, 0.05, 0.25, 0.025])

# 슬라이더 정의
slider_y0    = Slider(sp_y0   , 'y0'   , -20, 40, valinit =    y0_init)
slider_g     = Slider(sp_g    , 'g'    , 0.1, 20, valinit =     g_init)
slider_v     = Slider(sp_v    , 'v'    ,   0, 30, valinit =     v_init)
slider_theta = Slider(sp_theta, 'theta', -90, 90, valinit = theta_init)

# 초기곡선 렌더링
x, y = curve(0, y0_init, v_init, theta_init, g_init)
lines, = grid.plot(x, y, color = 'black', linewidth = 1)

# 슬라이더 수정 시 수행할 일 지정
def update(val):
    x, y = curve(0, slider_y0.val, slider_v.val, slider_theta.val, slider_g.val)
    lines.set_xdata(x)
    lines.set_ydata(y)
    fig.canvas.draw_idle()

slider_y0.on_changed(update)
slider_g.on_changed(update)
slider_v.on_changed(update)
slider_theta.on_changed(update)

grid.grid(ls = 'dotted')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-8-01.png)