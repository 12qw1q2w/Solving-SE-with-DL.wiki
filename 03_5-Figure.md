* [여러개의 그림 그리기](#여러개의-그림-그리기)

## 여러개의 그림 그리기

`pyplot.subpot2grid` 함수를 이용해서 여러개의 그림을 그릴 수 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [2, 1] # 화면을 2행 1열로 나눈다.

x = np.linspace(0, 2*np.pi, 100)

plt.subplot2grid(grid_size, (0, 0)) # (0, 0) 위치에 그림 생성
plt.plot(x, np.sin(x))

plt.subplot2grid(grid_size, (1, 0)) # (1, 0) 위치에 그림 생성
plt.plot(x, np.cos(x))

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-01.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [1, 2] # 화면을 1행 2열로 나눈다.

x = np.linspace(-2, 2, 100)

plt.subplot2grid(grid_size, (0, 0)) # (0, 0) 위치에 그림 생성
plt.plot(x, x**2)

plt.subplot2grid(grid_size, (0, 1)) # (0, 1) 위치에 그림 생성
plt.plot(x, 2*x)

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-02.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [2, 2] # 화면을 2행 2열로 나눈다.

x = np.linspace(-2, 2, 100)

plt.subplot2grid(grid_size, (0, 0)) # (0, 0) 위치에 그림 생성
plt.plot(x, x**2)

plt.subplot2grid(grid_size, (1, 0)) # (1, 0) 위치에 그림 생성
plt.plot(x, 2*x)

x = np.linspace(0, 2*np.pi, 100)

plt.subplot2grid(grid_size, (0, 1)) # (0, 1) 위치에 그림 생성
plt.plot(x, np.sin(x))

plt.subplot2grid(grid_size, (1, 1)) # (1, 1) 위치에 그림 생성
plt.plot(x, np.cos(x))

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-03.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [2, 2] # 화면을 2행 2열로 나눈다.

x = np.linspace(0, 2*np.pi, 100)

plt.subplot2grid(grid_size, (0, 0)) # (0, 0) 위치에 그림 생성
plt.plot(x, np.sin(x))

plt.subplot2grid(grid_size, (1, 0)) # (1, 0) 위치에 그림 생성
plt.plot(x, np.cos(x))

x = np.linspace(-np.pi/3, np.pi/3, 100)

plt.subplot2grid(grid_size, (0, 1), rowspan = 2) # (0, 1) 위치에 그림 생성, 그림을 2개 행으로 넓힘
plt.plot(x, np.tan(x))

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-04.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [2, 2] # 화면을 2행 2열로 나눈다.

x = np.linspace(-2, 2, 100)

plt.subplot2grid(grid_size, (0, 0)) # (0, 0) 위치에 그림 생성
plt.plot(x, x**2)

plt.subplot2grid(grid_size, (0, 1)) # (0, 1) 위치에 그림 생성
plt.plot(x, 2*x)

plt.subplot2grid(grid_size, (1, 0), colspan = 2) # (1, 0) 위치에 그림 생성, 그림을 2개 열로 넓힘
plt.plot(x, np.exp(-x**2))

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-05.png)

```python
import numpy as np
import matplotlib.pyplot as plt

grid_size = [3, 3] # 화면을 3행 3열로 나눈다.

x = np.linspace(-2, 2, 100)

# (0, 0) 위치에 그림 생성, 그림을 2행 2열로 넓힘
plt.subplot2grid(grid_size, (0, 0), rowspan = 2, colspan = 2) 
plt.plot(x, x**2)

# (0, 2) 위치에 그림 생성, 그림을 2행으로 넓힘
plt.subplot2grid(grid_size, (0, 2), rowspan = 2)
plt.plot(x, np.exp(x))

# (2, 0) 위치에 그림 생성, 그림을 3열로 넓힘
plt.subplot2grid(grid_size, (2, 0), colspan = 3)
plt.plot(x, np.exp(-x**2))

plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-DL/blob/image/03-5-06.png)