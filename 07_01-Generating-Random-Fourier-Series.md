아래는 푸리에 급수를 임의로 생성하고 그래프를 그리는 프로그램이다. 도중에 중단하려면 Shell에서 `Ctrl`+`C`를 누르면 된다.

[01_random_fourier.py](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/master/01_random_fourier.py)  
```python
import numpy as np
import matplotlib.pyplot as plt

N = 100

def tensor_sum(f, n0, N):
    s = np.zeros(f(n0).shape)
    for n in range(n0, N+1):
        s += f(n)
    return s

def random_fourier(x, nmax):
    a = np.random.random(nmax+1)-0.5
    b = np.random.random(nmax+1)-0.5
    f = lambda x: tensor_sum(lambda n: a[n]*np.sin(n*np.pi*x) + b[n]*np.cos(n*np.pi*x), 0, nmax)
    return f(x)

x = np.linspace(0, 1, N+1)

while True:
    plt.plot(x, random_fourier(x, np.random.randint(0, 32)))
    plt.show()
```
![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/07-1.png)