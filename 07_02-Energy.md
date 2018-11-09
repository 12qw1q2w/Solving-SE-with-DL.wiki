Potential ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20V), state ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cpsi)가 주어졌을 때 다음 식을 구하고자 한다.

![](https://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20%5Cleft%3CE%5Cright%3E%3D%5Cint_0%5E1%5Cleft%5B-%5Cfrac12%5Cfrac%7Bd%5E2%5Cpsi%7D%7Bdx%5E2%7D%5Cpsi%28x%29&plus;V%28x%29%5Cpsi%28x%29%5E2%20%5Cright%20%5Ddx)

아래는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20V%28x%29%3D0%2C%5C%3B%5Cpsi%28x%29%3D%5Csqrt2%5Csin%5Cpi%20x)일 때 이 값을 구하는 코드이다. 즉, 이것은 Infinite Square Well의 바닥상태 에너지를 구하는 코드이다. 이 코드를 이해하기 위해서는 [05 Numerical Analysis](https://github.com/12qw1q2w/Solving-SE-with-ML/wiki/05-Numerical-Analysis)의 하위 페이지들을 참고해야 한다.

[02_energy.py](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/master/02_energy.py)  
```python
import numpy as np

def summation(f, n0, N):
    s = 0
    for i in range(n0, N+1):
        s += f(i)
    return s

def integral(y, x):
    n = len(x) - 1
    dx = (x[-1] - x[0]) / n
    s1 = summation(lambda i: y[2*i-1], 1, n//2)
    s2 = summation(lambda i: y[4*i-2], 1, n//4)
    s3 = summation(lambda i: y[4*i], 1, n//4)
    return ( 28*y[0] - 28*y[-1] + 128*s1 + 48*s2 + 56*s3 ) * dx / 90

def energy(V, psi, x):
    psi1 = np.gradient(psi, x)
    psi2 = np.gradient(psi1, x)
    return integral( - psi2 * psi / 2 + V * psi * psi , x)

x = np.linspace(0, 1, 10**6+1)
V = (lambda x: np.zeros_like(x))(x)
psi = (lambda x: np.sqrt(2)*np.sin(np.pi*x))(x)

print(energy(V, psi, x))
print(np.pi**2/2)
```

> 4.934802200086646  
4.934802200544679

 첫번째 줄은 수치적으로 계산한 값이고, 두번째 줄은 이미 알고 있는 에너지값 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cfrac%7B%5Cpi%5E2%7D%7B2%7D)이다.