* [화면 분할](#화면-분할)
* [두 축의 scale을 동일하게 설정](#두-축의-scale을-동일하게-설정)
* [x축과 y축의 범위 설정](#x축과-y축의-범위-설정)
* [그림 크기 설정](#그림-크기-설정)
* [부그림 삽입](#부그림-삽입)
* [log 척도 설정](#log-척도-설정)
* [극좌표 설정](#극좌표-설정)

## 화면 분할

`pyplot.subpot2grid` 함수를 이용해서 화면을 분할할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [2, 1] # 화면을 2행 1열의 격자로 나눈다.

grid00 = plt.subplot2grid(grid_size, (0, 0)) # (0, 0) 위치
grid10 = plt.subplot2grid(grid_size, (1, 0)) # (1, 0) 위치

x = np.linspace(0, 2*np.pi, 100)

grid00.plot(x, np.sin(x)) # (0, 0) 위치에 곡선 추가
grid10.plot(x, np.cos(x)) # (1, 0) 위치에 곡선 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-01.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [1, 2] # 화면을 1행 2열의 격자로 나눈다.

grid00 = plt.subplot2grid(grid_size, (0, 0)) # (0, 0) 위치
grid01 = plt.subplot2grid(grid_size, (0, 1)) # (0, 1) 위치

x = np.linspace(-2, 2, 100)

grid00.plot(x, x**2) # (0, 0) 위치에 곡선 추가
grid01.plot(x, 2*x)  # (0, 1) 위치에 곡선 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-02.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [2, 2] # 화면을 2행 2열의 격자로 나눈다.

grid00 = plt.subplot2grid(grid_size, (0, 0)) # (0, 0) 위치
grid01 = plt.subplot2grid(grid_size, (0, 1)) # (0, 1) 위치
grid10 = plt.subplot2grid(grid_size, (1, 0)) # (1, 0) 위치
grid11 = plt.subplot2grid(grid_size, (1, 1)) # (1, 1) 위치

x = np.linspace(-2, 2, 100)

grid00.plot(x, x**2)      # (0, 0) 위치에 곡선 추가
grid10.plot(x, 2*x)       # (1, 0) 위치에 곡선 추가

x = np.linspace(0, 2*np.pi, 100)

grid01.plot(x, np.sin(x)) # (0, 1) 위치에 곡선 추가
grid11.plot(x, np.cos(x)) # (1, 1) 위치에 곡선 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-03.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [2, 2] # 화면을 2행 2열의 격자로 나눈다.

grid00 = plt.subplot2grid(grid_size, (0, 0))              # (0, 0) 위치
grid10 = plt.subplot2grid(grid_size, (1, 0))              # (1, 0) 위치
grid01 = plt.subplot2grid(grid_size, (0, 1), rowspan = 2) # (0, 1) 위치, 2개 행으로 넓힘

x = np.linspace(0, 2*np.pi, 100)

grid00.plot(x, np.sin(x)) # (0, 0) 위치에 곡선 추가
grid10.plot(x, np.cos(x)) # (1, 0) 위치에 곡선 추가

x = np.linspace(-np.pi/3, np.pi/3, 100)

grid01.plot(x, np.tan(x)) # (0, 1) 위치에 곡선 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-04.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [2, 2] # 화면을 2행 2열의 격자로 나눈다.

grid00 = plt.subplot2grid(grid_size, (0, 0))              # (0, 0) 위치
grid01 = plt.subplot2grid(grid_size, (0, 1))              # (0, 1) 위치
grid10 = plt.subplot2grid(grid_size, (1, 0), colspan = 2) # (1, 0) 위치, 2개 열로 넓힘

x = np.linspace(-2, 2, 100)

grid00.plot(x, x**2)          # (0, 0) 위치에 곡선 추가
grid01.plot(x, 2*x)           # (0, 1) 위치에 곡선 추가
grid10.plot(x, np.exp(-x**2)) # (1, 0) 위치에 곡선 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-05.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [3, 3] # 화면을 3행 3열의 격자로 나눈다.

grid00 = plt.subplot2grid(grid_size, (0, 0), rowspan = 2, colspan = 2) # (0, 0) 위치, 2행 2열로 넓힘
grid02 = plt.subplot2grid(grid_size, (0, 2), rowspan = 2)              # (0, 2) 위치, 2행으로 넓힘
grid20 = plt.subplot2grid(grid_size, (2, 0), colspan = 3)              # (2, 0) 위치, 그림을 3열로 넓힘

x = np.linspace(-2, 2, 100)

grid00.plot(x, x**2)          # (0, 0) 위치에 곡선 추가
grid02.plot(x, np.exp(x))     # (0, 2) 위치에 곡선 추가
grid20.plot(x, np.exp(-x**2)) # (2, 0) 위치에 곡선 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-06.png)

## 두 축의 scale을 동일하게 설정

아래와 같이 두 축의 scale을 동일하게 설정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)
plt.plot(x, x**2)
plt.axis('scaled') # 두 축의 scale을 동일하게 설정
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-07.png)

`plt.axis('scaled')` 부분을 지우면 아래와 같이 두 축의 scale이 동일하지 않게 그려진다.

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-08.png)

## x축과 y축의 범위 설정

`pyplot.xlim`, `pyplot.ylim` 함수를 사용해서 아래와 같이 x축과 y축의 범위를 직접 설정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)
plt.plot(x, x**2)

plt.xlim(-2, 2) # x축의 범위 설정
plt.ylim(-1, 5) # y축의 범위 설정

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-09.png)

## 그림 크기 설정

`plt.figure` 함수를 사용해서 아래와 같이 그림 크기를 설정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 5)) # 그림 크기 설정

x = np.linspace(-2, 2, 100)
plt.plot(x, x**2)

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-10.png)

## 부그림 삽입

`pyplot.axes` 함수를 이용해서 부그림을 삽입할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)
plt.plot(x, x**2)

sub_axes1 = plt.axes([0.2, 0.6, 0.25, 0.25]) # 부영역 생성
sub_axes2 = plt.axes([0.6, 0.6, 0.25, 0.25]) # 부영역 생성

x = np.linspace(0, 2*np.pi, 100)

sub_axes1.plot(x, np.sin(x)) # 부그림 추가
sub_axes2.plot(x, np.cos(x)) # 부그림 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-11.png)

## log 척도 설정

`pyplot.xscale`, `pyplot.yscale` 함수를 사용해서 x축 또는 y축을 log 척도로 설정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(1, 10, 100)

plt.plot(x, x, label='x')
plt.plot(x, np.log(x), label='log(x)')
plt.plot(x, np.exp(x), label='exp(x)')

plt.yscale('log') # y축을 log 척도로 설정
plt.legend()      # 범례 생성
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-12.png)

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(1, 10, 100)

plt.plot(x, x, label='x')
plt.plot(x, x**2, label='x^2')
plt.plot(x, x**3, label='x^3')
plt.plot(x, x**4, label='x^4')

plt.xscale('log') # x축을 log 척도로 설정
plt.yscale('log') # y축을 log 척도로 설정
plt.legend()      # 범례 생성
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-13.png)

## 극좌표 설정

`pyplot.axes`의 `polar`인수를 사용하여 극좌표로 설정할 수 있다. 각도의 단위는 라디안을 사용한다.

```python
import numpy as np
import matplotlib.pyplot as plt

plt.axes(polar = True) # 극좌표 설정

theta = np.linspace(0, 4*np.pi, 100)
plt.plot(theta, theta) # 첫번째 인수가 각도, 두번째 인수가 거리

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-14.png)

아래와 같이 극좌표 곡선을 그리는 함수를 정의해서 사용할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

# 극좌표를 직교좌표로 변환한 후 곡선을 추가하는 함수
def plt_plot_polar(theta, r, **args):
    plt.plot(r*np.cos(theta), r*np.sin(theta), **args)

plt.figure(figsize=(6.4, 6.4)) # 그림의 크기를 640 * 640 으로 설정
plt.xlim(-13, 13)              # x축의 범위를 -15부터 15까지 설정
plt.ylim(-13, 13)              # y축의 범위를 -15부터 15까지 설정
plt.grid(ls = 'dotted')        # 점선으로 된 격자선 추가

theta = np.linspace(0, 4*np.pi, 100)
plt_plot_polar(theta, theta)   # r = theta 곡선 추가

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-15.png)