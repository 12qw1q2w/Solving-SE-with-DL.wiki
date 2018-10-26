* [제목 추가](#제목-추가)
* [레이블 추가](#레이블-추가)
* [텍스트 추가](#텍스트-추가)
  * [텍스트 정렬](#텍스트-정렬)
  * [텍스트 상자](#텍스트-상자)
* [화살표 추가](#화살표-추가)
* [범례 추가](#범례-추가)
* [격자 추가](#격자-추가)
* [도형 추가](#도형-추가)
* [눈금 간격 설정](#눈금-간격-설정)

## 제목 추가

다음 코드는 제목을 추가한다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)

plt.title('y=x^2 over [-2, 2]')
plt.plot(x, x**2, color='black')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-01.png)

## 레이블 추가

다음 코드는 레이블을 추가한다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)

plt.title('y=x^2 over [-2, 2]')
plt.xlabel('x')
plt.ylabel('y')
plt.plot(x, x**2, color='black')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-02.png)

## 텍스트 추가

다음 코드는 텍스트를 추가한다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)

plt.text(-0.3, 0.15, 'Minimum')
plt.plot(x, x**2, color='black')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-03.png)

### 텍스트 정렬

아래와 같이 `va`, `ha` 인수를 이용해서 텍스트를 정렬할 수 있다.

```python
import matplotlib.pyplot as plt

plt.scatter(1, 0, color='black', s=10)
plt.text(1, 0, 'text')

plt.scatter(1, -1, color='black', s=10)
plt.text(1, -1, "va='center'", va='center')

plt.scatter(2, -1, color='black', s=10)
plt.text(2, -1, "va='top'", va='top')

plt.scatter(3, -1, color='black', s=10)
plt.text(3, -1, "va='bottom'", va='bottom')

plt.scatter(4, -1, color='black', s=10)
plt.text(4, -1, "va='baseline'", va='baseline')

plt.scatter(1, -2, color='black', s=10)
plt.text(1, -2, "ha='center'", ha='center')

plt.scatter(2, -2, color='black', s=10)
plt.text(2, -2, "ha='left'", ha='left')

plt.scatter(3, -2, color='black', s=10)
plt.text(3, -2, "ha='right'", ha='right')

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-04.png)

### 텍스트 상자

아래와 같이 텍스트 상자를 추가할 수 있다.

```python
import matplotlib.pyplot as plt

plt.text(0.5, 0.5, 'text', bbox={})
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-05.png)

아래와 같이 텍스트 상자의 색상과 스타일을 설정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.text(0.5, 0.5, 'text', bbox={
    'facecolor': 'white',
    'edgecolor': 'black',
    'boxstyle': 'round'
    })
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-06.png)

`bbox` 인수의 `'alpha'` 값을 이용해서 아래와 같이 텍스트 상자의 투명도를 설정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.text(0.5, 0.7, 'text', bbox={
    'alpha': 0.0
    })

plt.text(0.5, 0.6, 'text', bbox={
    'alpha': 0.2
    })

plt.text(0.5, 0.5, 'text', bbox={
    'alpha': 0.4
    })

plt.text(0.5, 0.4, 'text', bbox={
    'alpha': 0.6
    })

plt.text(0.5, 0.3, 'text', bbox={
    'alpha': 0.8
    })

plt.text(0.5, 0.2, 'text', bbox={
    'alpha': 1.0
    })

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-07.png)

`pad` 값을 이용해서 텍스트와 상자 사이의 여백을 조정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.text(0.5, 0.7, 'text', bbox={
    'pad': 0
    })

plt.text(0.5, 0.6, 'text', bbox={
    'pad': 2
    })

plt.text(0.5, 0.5, 'text', bbox={
    'pad': 4
    })

plt.text(0.5, 0.4, 'text', bbox={
    'pad': 6
    })

plt.text(0.5, 0.3, 'text', bbox={
    'pad': 8
    })

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-08.png)

## 화살표 추가

`pyplot.annotate` 함수를 이용해서 아래와 같이 화살표를 추가할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)

plt.plot(x, x**2, color='black')

plt.annotate(
    'minimum',
    xytext = (0, 1), # 텍스트의 위치
    xy = (0, 0),     # 화살표 끝의 위치
    ha = 'center',   # 텍스트를 가운데로 정렬
    arrowprops={}
    )

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-09.png)

아래와 같이 화살표의 색상을 설정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)

plt.plot(x, x**2, color='black')

plt.annotate(
    'minimum',
    xytext = (0, 1),          # 텍스트의 위치
    xy = (0, 0),              # 화살표 끝의 위치
    ha = 'center',            # 텍스트를 가운데로 정렬
    arrowprops={
        'facecolor': 'white', # 화살표의 색상
        'edgecolor': 'red'    # 화살표 가장자리의 색상
        }
    )

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-10.png)

`arrowprops` 인수의 `'arrowstyle'` 값으로 화살표의 스타일을 설정할 수 있다.

```python
import matplotlib.pyplot as plt

plt.annotate('1', xytext = (0.2, 0.9), xy = (0.8, 0.9), arrowprops={})
plt.annotate('2', xytext = (0.2, 0.8), xy = (0.8, 0.8), arrowprops={'arrowstyle': 'simple'})
plt.annotate('3', xytext = (0.2, 0.7), xy = (0.8, 0.7), arrowprops={'arrowstyle': 'fancy'})
plt.annotate('4', xytext = (0.2, 0.6), xy = (0.8, 0.6), arrowprops={'arrowstyle': 'wedge'})
plt.annotate('5', xytext = (0.2, 0.5), xy = (0.8, 0.5), arrowprops={'arrowstyle': '->'})
plt.annotate('6', xytext = (0.2, 0.4), xy = (0.8, 0.4), arrowprops={'arrowstyle': '<-'})
plt.annotate('7', xytext = (0.2, 0.3), xy = (0.8, 0.3), arrowprops={'arrowstyle': '<->'})
plt.annotate('8', xytext = (0.2, 0.2), xy = (0.8, 0.2), arrowprops={'arrowstyle': '-'})

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-11.png)

## 범례 추가

`pyplot.legend` 함수를 사용해서 아래와 같이 범례를 추가할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 100)

plt.plot(x, np.sin(x), label='sin(x)')
plt.plot(x, np.cos(x), label='cos(x)')

plt.legend() # 범례 추가
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-12.png)

`loc` 인수로 범례의 위치를 설정할 수 있다. 사용가능한 값은  
`'upper left'`, `'upper center'`, `'upper right'`,  
`'center left'`, `'center'`, `'center right'`,  
`'lower left'`, `'lower center'`, `'lower right'`  
이다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 100)

plt.plot(x, np.sin(x), label='sin(x)')
plt.plot(x, np.cos(x), label='cos(x)')

plt.legend(loc = 'upper right')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-13.png)

## 격자 추가

`pyplot.grid` 함수를 사용해서 격자를 추가할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)

plt.plot(x, x**2)
plt.grid() # 격자 추가
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-14.png)

아래와 같이 `lw` 인수로 굵기, `ls` 인수로 스타일, `c` 인수로 색상을 설정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)

plt.plot(x, x**2)
plt.grid(lw = 2, ls = '--', c = '0.9')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-15.png)

## 도형 추가

아래와 같이 원, 직사각형, 타원을 추가할 수 있다.

```python
import matplotlib.pyplot as plt
import matplotlib.patches as patches

# 원
shape = patches.Circle((0, 0), radius = 1)
plt.gca().add_patch(shape)

# 직사각형
shape = patches.Rectangle((2, 0), 2, 1)
plt.gca().add_patch(shape)

# 타원
shape = patches.Ellipse((0, -2), 2, 1)
plt.gca().add_patch(shape)

# 기울어진 타원
shape = patches.Ellipse((3, -2), 2, 1, angle = 45)
plt.gca().add_patch(shape)

plt.grid(ls = 'dotted')
plt.axis('scaled')
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-16.png)

아래와 같이 다각형을 추가할 수 있다.

```python
import matplotlib.pyplot as plt
import matplotlib.patches as patches

shape = patches.Polygon([[0, 0], [2, 1], [1, 2]]) # 다각형 정의
plt.gca().add_patch(shape)                        # 다각형 추가

plt.grid(ls = 'dotted') # 격자 추가
plt.axis('scaled')      # Uniform scale
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-17.png)

## 눈금 간격 설정

아래와 같이 눈금 간격을 직접 설정할 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker

x = np.linspace(-15, 15, 100)

ax = plt.axes()
ax.xaxis.set_major_locator(ticker.MultipleLocator(5))  # x축 큰 눈금 간격 정의
ax.xaxis.set_minor_locator(ticker.MultipleLocator(1))  # x축 작은 눈금 간격 정의
ax.yaxis.set_major_locator(ticker.MultipleLocator(50)) # y축 큰 눈금 간격 정의
ax.yaxis.set_minor_locator(ticker.MultipleLocator(10)) # y축 작은 눈금 간격 정의

plt.plot(x, x**2)
plt.grid(ls = 'dotted') # 격자 추가
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-18.png)

`pyplot.grid` 함수의 `which` 인수를 이용해서 작은 눈금의 격자를 추가할 수 있다. `which` 인수로 사용가능한 값은 `'major'`, `'minor'`, `'both'`가 있다.

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker

x = np.linspace(-15, 15, 100)

ax = plt.axes()
ax.xaxis.set_major_locator(ticker.MultipleLocator(5))  # x축 큰 눈금 간격 정의
ax.xaxis.set_minor_locator(ticker.MultipleLocator(1))  # x축 작은 눈금 간격 정의
ax.yaxis.set_major_locator(ticker.MultipleLocator(50)) # y축 큰 눈금 간격 정의
ax.yaxis.set_minor_locator(ticker.MultipleLocator(10)) # y축 작은 눈금 간격 정의

plt.plot(x, x**2)
plt.grid(ls = 'dotted', which='minor') # 격자 추가
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-4-19.png)