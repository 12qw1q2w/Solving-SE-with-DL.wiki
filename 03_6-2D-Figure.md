* [2차원 배열 시각화](#2차원-배열-시각화)
  * [컬러바 추가](#컬러바-추가)
* [2차원 스칼라장 시각화](#2차원-스칼라장-시각화)
* [2차원 벡터장 시각화](#2차원-벡터장-시각화)
* [2차원 벡터장선 시각화](#2차원-벡터장선-시각화)

## 2차원 배열 시각화

`pyplot.imshow` 함수를 이용해서 2차원 배열을 시각화할 수 있다. 아래는 이를 이용해서 Mandelbrot 집합을 시각화한 것이다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.cm as cm

def iter_count(c, iter_max = 64):
    z = 0
    for n in range(iter_max):
        if abs(z) > 2:
            return n
        z = z**2 + c
    return iter_max

N = 2**9

xmin, xmax, ymin, ymax = -2.2, 0.8, -1.5, 1.5
X = np.linspace(xmin, xmax, N)
Y = np.linspace(ymin, ymax, N)
Z = np.zeros((N, N), dtype='int64')

for i, y in enumerate(Y):
    for j, x in enumerate(X):
        Z[i, j] = iter_count(complex(x, y))

plt.figure(figsize=(8, 8))
plt.imshow(Z, cm.binary, extent=(xmin, xmax, ymin, ymax))
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-6-01.png)

### 컬러바 추가

`pyplot.colorbar` 함수를 이용해서 아래와 같이 컬러바를 추가할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.cm as cm

def iter_count(c, iter_max = 64):
    z = 0
    for n in range(iter_max):
        if abs(z) > 2:
            return n
        z = z**2 + c
    return iter_max

N = 2**9

xmin, xmax, ymin, ymax = -2.2, 0.8, -1.5, 1.5
X = np.linspace(xmin, xmax, N)
Y = np.linspace(ymin, ymax, N)
Z = np.zeros((N, N), dtype='int64')

for i, y in enumerate(Y):
    for j, x in enumerate(X):
        Z[i, j] = iter_count(complex(x, y))

plt.figure(figsize=(8, 8))
plt.imshow(Z, cm.binary, extent=(xmin, xmax, ymin, ymax))

cb = plt.colorbar()
cb.set_label('Iteration count')

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-6-02.png)

`pyplot.colorbar`의 `orientation` 인수로 컬러바의 방향을 설정할 수 있고, `shrink` 인수로 컬러바의 크기를 설정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.cm as cm

def iter_count(c, iter_max = 64):
    z = 0
    for n in range(iter_max):
        if abs(z) > 2:
            return n
        z = z**2 + c
    return iter_max

N = 2**9

xmin, xmax, ymin, ymax = -2.2, 0.8, -1.5, 1.5
X = np.linspace(xmin, xmax, N)
Y = np.linspace(ymin, ymax, N)
Z = np.zeros((N, N), dtype='int64')

for i, y in enumerate(Y):
    for j, x in enumerate(X):
        Z[i, j] = iter_count(complex(x, y))

plt.figure(figsize=(8, 8))
plt.imshow(Z, cm.binary, extent=(xmin, xmax, ymin, ymax))

cb = plt.colorbar(orientation = 'horizontal', shrink = 0.5)
cb.set_label('Iteration count')

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-6-03.png)

## 2차원 스칼라장 시각화

`pyplot.pcolormesh` 함수를 이용해서 아래와 같이 2차원 스칼라장을 시각화할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.cm as cm

x = np.linspace(-3, 3, 256)
y = np.linspace(-3, 3, 256)
x, y = np.meshgrid(x, y)
z = x * np.sinc(x**2 + y**2)

plt.figure(figsize=(6.4, 6.4))
plt.pcolormesh(x, y, z, cmap = cm.gray)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-6-04.png)

## 2차원 벡터장 시각화

`pyplot.quiver` 함수를 이용해서 아래와 같이 2차원 벡터장을 시각화할 수 있다. 아래는 벡터장 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cvec%20F%28x%2Cy%29%3D%28-y%2Cx%29)를 시각화한 것이다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-6, 6, 13)
y = np.linspace(-6, 6, 13)
x, y = np.meshgrid(x, y)
Fx, Fy = -y, x

plt.figure(figsize = (6.4, 6.4))
plt.quiver(x, y, Fx, Fy)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-6-05.png)

## 2차원 벡터장선 시각화

`pyplot.streamplot` 함수를 이용해서 아래와 같이 2차원 벡터장선을 시각화할 수 있다. 아래는 벡터장 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cvec%20F%28x%2Cy%29%3D%28-y%2Cx%29)의 벡터장선을 시각화한 것이다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-6, 6, 13)
y = np.linspace(-6, 6, 13)
x, y = np.meshgrid(x, y)
Fx, Fy = -y, x

plt.figure(figsize = (6.4, 6.4))
plt.streamplot(x, y, Fx, Fy, color = 'black', linewidth = 0.5)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-6-06.png)

아래는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%28-1%2C0%29)에 양전하가 있고 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%281%2C0%29)에 음전하가 있을 때 전기력선을 시각화한 것이다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)
y = np.linspace(-2, 2, 100)
x, y = np.meshgrid(x, y)

# (-1, 0)에 양전하가 있고 (1, 0)에 음전하가 있을 때 전기장
Ex = (x+1) / ((x+1)**2 + y**2)**(3/2) - (x-1) / ((x-1)**2 + y**2)**(3/2) # 전기장의 x성분
Ey = y / ((x+1)**2 + y**2)**(3/2) - y / ((x-1)**2 + y**2)**(3/2)         # 전기장의 y성분

plt.figure(figsize = (6.4, 6.4)) # 그림의 크기를 640 * 640으로 설정
plt.streamplot(x, y, Ex, Ey, color = 'black', linewidth = 0.5) # 전기장선 추가

plt.scatter(-1, 0, color = 'red', s = 1000) # 빨간 점 추가
plt.scatter(1, 0, color = 'blue', s = 1000) # 파란 점 추가
plt.text(-1, 0, '+', size = 16, color='white', ha='center', va='center') # '+' 글자 추가
plt.text(1, 0, '-', size = 16, color='white', ha='center', va='center')  # '-' 글자 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-6-07.png)