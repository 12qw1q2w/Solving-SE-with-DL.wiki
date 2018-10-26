대부분의 스크립트에서 numpy 모듈을 사용하므로 numpy가 사전에 설치되어 있어야 한다.

* [함수의 그래프 그리기](#함수의-그래프-그리기)
* [도함수의 그래프 그리기](#도함수의-그래프-그리기)
* [점 그리기](#점-그리기)
* [색상 지정하기](#색상-지정하기)
* [막대 그래프 그리기](#막대-그래프-그리기)
* [선 패턴 설정](#선-패턴-설정)
* [선 굵기 설정](#선-굵기-설정)
* [채우기 패턴 설정](#채우기-패턴-설정)
* [점 스타일 설정](#점-스타일-설정)
* [점 크기 설정](#점-크기-설정)
* [기본 설정](#기본-설정)

## 함수의 그래프 그리기

구간 ![](http://latex.codecogs.com/png.latex?%5B-2%2C2%5D)에서 ![](http://latex.codecogs.com/png.latex?y%3Dx%5E2)의 그래프를 그리기 위해서는 아래 스크립트를 입력하고 저장 후 실행하면 된다. sample의 갯수는 100개로 하였다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)
plt.plot(x, x**2)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-01.png)

구간 ![](http://latex.codecogs.com/png.latex?%5B0%2C2%5Cpi%5D)에서 ![](http://latex.codecogs.com/png.latex?y%3D%5Csin%20x)와 ![](http://latex.codecogs.com/png.latex?y%3D%5Ccos%20x)의 그래프를 그리기 위해서는 아래 스크립트를 입력하고 저장 후 실행하면 된다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2*np.pi, 100)
plt.plot(x, np.sin(x))
plt.plot(x, np.cos(x))
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-02.png)

## 도함수의 그래프 그리기

함수 ![](http://latex.codecogs.com/png.latex?y%3De%5E%7B-x%5E2%7D)와 그 도함수의 그래프를 그리려면 아래 스크립트를 입력하고 저장 후 실행하면 된다.

```python
import numpy as np
import matplotlib.pyplot as plt

def plt_slope(x, y):
    xs = x[1:] - x[:-1]
    ys = y[1:] - y[:-1]
    plt.plot(x[1:], ys / xs)

x = np.linspace(-3, 3, 100)
y = np.exp(-x**2)
plt.plot(x, y)
plt_slope(x, y)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-03.png)

## 점 그리기

점 ![](http://latex.codecogs.com/png.latex?%280%2C0%29)을 그리려면 아래 스크립트를 입력하고 저장후 실행하면 된다.

```python
import matplotlib.pyplot as plt

plt.scatter(0, 0)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-04.png)

아래는 100개의 점을 무작위로 그리는 스크립트이다. (`rand` 함수에 관해서는 [02_3 NumPy Functions](https://github.com/12qw1q2w/Solving-SE-with-DL/wiki/02_3-NumPy-Functions#rand) 참고)

```python
import numpy as np
import matplotlib.pyplot as plt

plt.scatter(np.random.rand(100), np.random.rand(100))
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-05.png)

아래는 구간 ![](http://latex.codecogs.com/png.latex?%5B-2%2C2%5D)에서 ![](http://latex.codecogs.com/png.latex?y%3Dx%5E2)의 등간격 sample 50개를 그리는 스크립트이다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 50)
plt.scatter(x, x**2)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-06.png)

## 색상 지정하기

* [미리 정의된 색상](#미리-정의된-색상)
* [RGB로 정의하기](#RGB로-정의하기)
* [RGB와 투명도로 정의하기](#RGB와-투명도로-정의하기)
* [회색 계열](#회색-계열)
* [점의 가장자리 색상 지정하기](#점의-가장자리-색상-지정하기)

### 미리 정의된 색상

빨간색 그래프를 그리려면 다음 스크립트를 입력하고 저장 후 실행하면 된다. `color` 인수로 색깔을 지정할 수 있다. `'r'`은 red의 별칭이다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)
plt.plot(x, x**2, color='r')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-07.png)

다음 도표는 몇가지 색상들의 별칭이다.

|별칭|색상|
|:-:|:-:|
|r|빨강(Red)|
|g|초록(Green)|
|b|파랑(Blue)|
|k|검정(Black)|
|w|하양(White)|
|y|노랑(Yellow)|
|c|청록(Cyan)|
|m|자홍(Magenta)|

```python
import matplotlib.pyplot as plt

plt.plot([0, 1], [8, 8], color='r')
plt.plot([0, 1], [7, 7], color='g')
plt.plot([0, 1], [6, 6], color='b')
plt.plot([0, 1], [5, 5], color='k')
plt.plot([0, 1], [4, 4], color='w')
plt.plot([0, 1], [3, 3], color='y')
plt.plot([0, 1], [2, 2], color='c')
plt.plot([0, 1], [1, 1], color='m')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-08.png)

### RGB로 정의하기

아래와 같이 `color`를 RGB 성분으로 정의할 수 있다. 첫번째 성분이 R(빨강), 두번째 성분이 G(초록), 세번째 성분이 B(파랑)이고 0 이상 1 이하의 값을 가져야 한다.

```python
import matplotlib.pyplot as plt

plt.plot([0, 1], [8, 8], color=(0, 0, 0))
plt.plot([0, 1], [7, 7], color=(1, 0, 0))
plt.plot([0, 1], [6, 6], color=(0, 1, 0))
plt.plot([0, 1], [5, 5], color=(0, 0, 1))
plt.plot([0, 1], [4, 4], color=(1, 1, 0))
plt.plot([0, 1], [3, 3], color=(0, 1, 1))
plt.plot([0, 1], [2, 2], color=(1, 0, 1))
plt.plot([0, 1], [1, 1], color=(1, 1, 1))
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-09.png)

### RGB와 투명도로 정의하기

4번째 성분으로 투명도를 정의할 수 있다. 0 이상 1 이하의 값이고 0에 가까울수록 선명하고 1에 가까울수록 투명하다.

```python
import matplotlib.pyplot as plt

plt.plot([0, 1], [5, 5], color=(1, 0, 0, 0.0))
plt.plot([0, 1], [4, 4], color=(1, 0, 0, 0.2))
plt.plot([0, 1], [3, 3], color=(1, 0, 0, 0.4))
plt.plot([0, 1], [2, 2], color=(1, 0, 0, 0.6))
plt.plot([0, 1], [1, 1], color=(1, 0, 0, 0.8))
plt.plot([0, 1], [0, 0], color=(1, 0, 0, 1.0))
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-10.png)

### 회색 계열

`'0.75'` 처럼 0 이상 1 이하의 값을 따옴표 사이에 넣으면 회색을 정의할 수 있다. 0에 가까울수록 어둡고 1에 가까울수록 밝은 색이다.

```python
import matplotlib.pyplot as plt

plt.plot([0, 1], [5, 5], color='0.0')
plt.plot([0, 1], [4, 4], color='0.2')
plt.plot([0, 1], [3, 3], color='0.4')
plt.plot([0, 1], [2, 2], color='0.6')
plt.plot([0, 1], [1, 1], color='0.8')
plt.plot([0, 1], [0, 0], color='1.0')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-11.png)

### 점의 가장자리 색상 지정하기

`edgecolor` 인수로 점의 가장자리 색상을 지정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

plt.scatter(np.random.rand(100), np.random.rand(100), color=(1, 1, 1), edgecolor=(0, 0, 0))
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-12.png)

## 막대 그래프 그리기

아래와 같이 막대 그래프를 그릴 수 있다. 아래는 ![](http://latex.codecogs.com/png.latex?x%3D0%2C1%2C%5Ccdots%2C10)에서 ![](http://latex.codecogs.com/png.latex?x%5E2)의 꺽은선 그래프와 막대 그래프를 그리는 스크립트이다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.arange(0, 11)
y = x**2
plt.plot(x, y, color='black')                   # 꺽은선 그래프
plt.bar(x, y, color='white', edgecolor='black') # 막대 그래프
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-13.png)

## 선 패턴 설정

아래와 같이 `linestyle` 인수를 이용해서 선 패턴을 지정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.plot([0, 1], [4, 4], color='black', linestyle='solid')
plt.plot([0, 1], [3, 3], color='black', linestyle='dashed')
plt.plot([0, 1], [2, 2], color='black', linestyle='dotted')
plt.plot([0, 1], [1, 1], color='black', linestyle='dashdot')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-14.png)

## 선 굵기 설정

아래와 같이 `linewidth` 인수를 이용해서 선 굵기를 지정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.plot([0, 1], [5, 5], color='black', linewidth=0.5)
plt.plot([0, 1], [4, 4], color='black', linewidth=1)
plt.plot([0, 1], [3, 3], color='black', linewidth=2)
plt.plot([0, 1], [2, 2], color='black', linewidth=3)
plt.plot([0, 1], [1, 1], color='black', linewidth=4)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-15.png)

## 채우기 패턴 설정

아래와 같이 `hatch` 인수로 채우기 패턴을 지정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.bar(0, 1, color='white', edgecolor='black')
plt.bar(1, 1, color='white', edgecolor='black', hatch='/')
plt.bar(2, 1, color='white', edgecolor='black', hatch='\\')
plt.bar(3, 1, color='white', edgecolor='black', hatch='|')
plt.bar(4, 1, color='white', edgecolor='black', hatch='-')
plt.bar(5, 1, color='white', edgecolor='black', hatch='+')
plt.bar(6, 1, color='white', edgecolor='black', hatch='x')
plt.bar(7, 1, color='white', edgecolor='black', hatch='o')
plt.bar(8, 1, color='white', edgecolor='black', hatch='O')
plt.bar(9, 1, color='white', edgecolor='black', hatch='.')
plt.bar(10, 1, color='white', edgecolor='black', hatch='*')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-16.png)

## 점 스타일 설정

아래와 같이 `marker` 인수로 점 스타일을 설정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.scatter(1, 4, color='black', marker='.')
plt.scatter(2, 4, color='black', marker='o')
plt.scatter(3, 4, color='black', marker='+')
plt.scatter(4, 4, color='black', marker='x')
plt.scatter(5, 4, color='black', marker='^')
plt.scatter(6, 4, color='black', marker='s')

plt.scatter(1, 3, color='black', marker=0)
plt.scatter(2, 3, color='black', marker=1)
plt.scatter(3, 3, color='black', marker=2)
plt.scatter(4, 3, color='black', marker=3)

plt.scatter(1, 2, color='black', marker=4)
plt.scatter(2, 2, color='black', marker=5)
plt.scatter(3, 2, color='black', marker=6)
plt.scatter(4, 2, color='black', marker=7)

plt.scatter(1, 1, color='black', marker=8)
plt.scatter(2, 1, color='black', marker=9)
plt.scatter(3, 1, color='black', marker=10)
plt.scatter(4, 1, color='black', marker=11)

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-17.png)

아래와 같이 점과 꺽은선 그래프를 함께 표시할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 10)

plt.plot(x, x**2, color='black', marker='o')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-18.png)

sample의 수가 너무 많을 때 `markevery` 인수를 사용하여 제어할 수 있다. 예를 들어 `markevery=10`이면 10개의 sample마다 점을 표시한다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2*np.pi, 100)
y = np.sin(x)

plt.plot(x, y, color='black', marker='o')
plt.plot(x, y - 1, color='black', marker='o', markevery=10)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-19.png)

## 점 크기 설정

아래와 같이 `s` 인수로 점 크기를 설정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.scatter(-2, 0, color='black', s=0.01)
plt.scatter(-1, 0, color='black', s=0.1)
plt.scatter(0, 0, color='black', s=1)
plt.scatter(1, 0, color='black', s=10)
plt.scatter(2, 0, color='black', s=100)
plt.scatter(3, 0, color='black', s=1000)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-20.png)

## 기본 설정

아래와 같이 배경, 축, 레이블 등의 색상과 선의 기본 두께를 설정할 수 있다.

```python
import numpy as np
import matplotlib as mpl
import matplotlib.pyplot as plt

mpl.rc('figure', facecolor='gray')
mpl.rc('axes', facecolor='black', edgecolor='red')
mpl.rc('xtick', color='blue')
mpl.rc('ytick', color='blue')
mpl.rc('lines', linewidth=1)

x = np.linspace(-2, 2, 100)
plt.plot(x, x**2, color='white')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-2-21.png)