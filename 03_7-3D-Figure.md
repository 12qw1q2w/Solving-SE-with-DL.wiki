`mpl_toolkits.mplot3d.Axes3D`모듈을 불러들이면 3차원 그림을 그릴 수 있다.

* [3차원 곡선 그리기](#3차원-곡선-그리기)
* [3차원 곡면 그리기](#3차원-곡면-그리기)

## 3차원 곡선 그리기

아래와 같이 3차원 곡선을 그릴 수 있다. 여기서는 곡선 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B80%7D%20%5Cvec%20r%5Cleft%28t%5Cright%29%3D%28t%2C%5Ccos%20t%2C%5Csin%20t%29)를 그렸다.

```python
import numpy as np
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.pyplot as plt

fig = plt.figure(figsize=(6.4, 6.4)) # 그림의 크기를 640 * 640으로 설정
axis = fig.gca(projection = '3d')    # 3차원 좌표계로 설정

axis.set_xlabel('x') # x축 이름 추가
axis.set_ylabel('y') # y축 이름 추가
axis.set_zlabel('z') # z축 이름 추가

t = np.linspace(0, 8*np.pi, 200)
axis.plot(t, np.cos(t), np.sin(t), linewidth=0.5, color='black') # 3차원 곡선 생성

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-7-01.png)

## 3차원 곡면 그리기

`plot_surface` 함수를 이용해서 3차원 곡면을 그릴 수 있다. 여기서는 곡면 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B90%7D%20z%3Dx%5E2&plus;y%5E2)를 그렸다.

```python
import numpy as np
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.pyplot as plt
import matplotlib.cm as cm

fig = plt.figure()
axis = fig.gca(projection = '3d') # 3차원 좌표계로 설정

x = np.linspace(-2, 2, 100)
y = np.linspace(-2, 2, 100)
x, y = np.meshgrid(x, y)

axis.plot_surface(x, y, x**2 + y**2, cmap = cm.gray) # 3차원 곡면 생성

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-7-02.png)

아래는 반지름이 1인 구를 그린 것이다.

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.cm as cm

fig = plt.figure(figsize = (6.4, 6.4)) # 그림의 크기를 640 * 640으로 설정
axis = fig.gca(projection = '3d')      # 3차원 좌표계로 설정

# 구면좌표 생성
theta = np.linspace(0, np.pi, 100)
phi = np.linspace(0, 2*np.pi, 100)
theta, phi = np.meshgrid(theta, phi)

# 구면좌표를 직교좌표로 변환
x = np.sin(theta)*np.cos(phi)
y = np.sin(theta)*np.sin(phi)
z = np.cos(theta)

axis.plot_surface(x, y, z, cmap = cm.gray) # 3차원 곡면 생성

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-7-03.png)

표면의 검은 곡선을 제거하려면 `antialiased=False`를 입력하면 된다.

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.cm as cm

fig = plt.figure(figsize = (6.4, 6.4)) # 그림의 크기를 640 * 640으로 설정
axis = fig.gca(projection = '3d')      # 3차원 좌표계로 설정

# 구면좌표 생성
theta = np.linspace(0, np.pi, 100)
phi = np.linspace(0, 2*np.pi, 100)
theta, phi = np.meshgrid(theta, phi)

# 구면좌표를 직교좌표로 변환
x = np.sin(theta)*np.cos(phi)
y = np.sin(theta)*np.sin(phi)
z = np.cos(theta)

# 3차원 곡면 생성, 표면의 곡선 제거
axis.plot_surface(x, y, z, cmap=cm.gray, antialiased=False)

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-7-04.png)

`color` 인수를 입력하면 한가지 색으로 채색할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.cm as cm

fig = plt.figure(figsize = (6.4, 6.4)) # 그림의 크기를 640 * 640으로 설정
axis = fig.gca(projection = '3d')      # 3차원 좌표계로 설정

# 구면좌표 생성
theta = np.linspace(0, np.pi, 100)
phi = np.linspace(0, 2*np.pi, 100)
theta, phi = np.meshgrid(theta, phi)

# 구면좌표를 직교좌표로 변환
x = np.sin(theta)*np.cos(phi)
y = np.sin(theta)*np.sin(phi)
z = np.cos(theta)

# 3차원 곡면 생성, 표면의 곡선 제거, 하늘색으로 채색
axis.plot_surface(x, y, z, antialiased=False, color=(0.5, 0.5, 1))

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-7-05.png)

아래와 같이 면을 제거하고 표면의 곡선만 남은 철사구조를 그릴 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.cm as cm

fig = plt.figure(figsize = (6.4, 6.4)) # 그림의 크기를 640 * 640으로 설정
axis = fig.gca(projection = '3d')      # 3차원 좌표계로 설정

# 구면좌표 생성
theta = np.linspace(0, np.pi, 100)
phi = np.linspace(0, 2*np.pi, 100)
theta, phi = np.meshgrid(theta, phi)

# 구면좌표를 직교좌표로 변환
x = np.sin(theta)*np.cos(phi)
y = np.sin(theta)*np.sin(phi)
z = np.cos(theta)

# 3차원 철사구조 생성
axis.plot_wireframe(x, y, z, linewidth=0.5, color='black')

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-7-06.png)

아래는 도넛 모양의 매개곡면 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20x%3D%28R&plus;r%5Csin%5Ctheta%29%5Ccos%5Cphi%20%2C%5Cquad%20y%3D%28R&plus;r%5Csin%5Ctheta%29%5Csin%5Cphi%20%2C%5Cquad%20z%3Dr%5Ccos%5Ctheta)을 그린 것이다.

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.cm as cm

R = 1.0
r = 0.25

angle = np.linspace(0, 2*np.pi, 100)
theta, phi = np.meshgrid(angle, angle)

x = (R + r * np.sin(theta)) * np.cos(phi)
y = (R + r * np.sin(theta)) * np.sin(phi)
z = r * np.cos(theta)

fig = plt.figure(figsize = (6.4, 6.4)) # 그림의 크기를 640 * 640으로 설정
axis = fig.gca(projection = '3d')      # 3차원 좌표계로 설정

# 3차원 철사구조 생성
axis.plot_wireframe(x, y, z, linewidth=0.5, color='black')

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-7-07.png)

그런데 이것은 z축의 범위가 좁아서 z축으로 잡아당긴 모양이 나타났다. 이 현상을 방지하려면 아래와 같이 축의 범위를 직접 설정하면 된다.

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
import matplotlib.cm as cm

R = 1.0
r = 0.25

angle = np.linspace(0, 2*np.pi, 100)
theta, phi = np.meshgrid(angle, angle)

x = (R + r * np.sin(theta)) * np.cos(phi)
y = (R + r * np.sin(theta)) * np.sin(phi)
z = r * np.cos(theta)

fig = plt.figure(figsize = (6.4, 6.4)) # 그림의 크기를 640 * 640으로 설정
axis = fig.gca(projection = '3d')      # 3차원 좌표계로 설정

# 축의 범위 설정
axis.set_xlim3d(-1, 1)
axis.set_ylim3d(-1, 1)
axis.set_zlim3d(-1, 1)

# 3차원 철사구조 생성
axis.plot_wireframe(x, y, z, linewidth=0.5, color='black')

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-7-08.png)