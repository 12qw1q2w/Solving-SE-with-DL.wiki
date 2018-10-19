* [직사각형 공식 (Rectangular Formula)](#rectangular-formula)
* [사다리꼴 공식 (Trapezoidal Formula)](#trapezoidal-formula)
* [Boole 공식 (Boole Formula)](#boole-formula)
* [NumPy의 trapz 함수를 이용한 적분](#numpy의-trapz-함수를-이용한-적분)
* [SciPy의 quad 함수를 이용한 적분](#scipy의-quad-함수를-이용한-적분)
* [SciPy의 romberg 함수를 이용한 적분](#scipy의-romberg-함수를-이용한-적분)
* [SciPy의 romb 함수를 이용한 적분](#scipy의-romb-함수를-이용한-적분)
* [부정적분](#부정적분)

## Rectangular Formula
함수 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f)의 구간 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Ba%2C%5C%3Bb%5D) 위에서의 적분은 근사적으로 아래 식과 같다.

![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cint_a%5Ebf%28x%29%5C%2Cdx%5Ccong%5Csum_%7Bi%3D1%7D%5Enf%28x_i%29%5C%2Cdx%5Cqquad%5Cleft%28dx%3D%5Cfrac%7Bb-a%7D%7Bn%7D%2C%5Cquad%20x_i%3Da&plus;i%5C%2Cdx%20%5Cright%20%29)

이 값은 함수 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f)와 세 변수 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20a%2C%5C%3Bb%2C%5C%3Bn)에 의해서 결정된다. 따라서 이것을 함수 `integral(f, a, b, n)`으로 정의하자. 이것은 `summation` 함수를 이용하여 아래와 같이 정의할 수 있다. ([05_2 Summation](https://github.com/12qw1q2w/Solving-SE-with-ML/wiki/05_2-Summation) 참고)

```python
import numpy as np

summation = lambda f, n0, N: np.sum(f(np.arange(n0, N+1)))

def integral(f, a, b, n=10**6):
    x = np.linspace(a, b, n+1)
    dx = (b - a) / n
    return summation(lambda i: f(x[i]), 1, n) * dx
```

위 함수를 사용할 때 `n`을 입력하지 않으면 `n=10**6`이 입력된다.

예를 들어 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cint_0%5E1x%5E2%5C%2Cdx)를 계산하려면 아래와 같이 코드를 작성하여 실행하면 된다.

```python
import numpy as np

summation = lambda f, n0, N: np.sum(f(np.arange(n0, N+1)))

def integral(f, a, b, n=10**6):
    x = np.linspace(a, b, n+1)
    dx = (b - a) / n
    return summation(lambda i: f(x[i]), 1, n) * dx

print(integral(lambda x: x**2, 0, 1))
```

> 0.3333338333335001

## Trapezoidal Formula

아래의 사다리꼴 공식(Trapezoidal Formula)을 사용하면 직사각형 공식보다 더 정확한 값을 얻을 수 있다.

![](http://latex.codecogs.com/png.latex?%5Cint_a%5Ebf%28x%29dx%5Ccong%5Cleft%5B%5Cfrac%7Bf%28a%29&plus;f%28b%29%7D%7B2%7D&plus;%5Csum_%7Bi%3D1%7D%5E%7Bn-1%7Df%28x_i%29%20%5Cright%20%5Ddx%20%5Cqquad%20%5Cleft%28dx%3D%5Cfrac%7Bb-a%7D%7Bn%7D%2C%5Cquad%20x_i%3Da&plus;i%5C%2Cdx%20%5Cright%20%29)

이 공식을 사용해서 `integral` 함수를 아래와 같이 정의할 수 있다.

```python
import numpy as np

summation = lambda f, n0, N: np.sum(f(np.arange(n0, N+1)))

def integral(f, a, b, n=10**6):
    x = np.linspace(a, b, n+1)
    dx = (b - a) / n
    return ((f(a) + f(b)) / 2 + summation(lambda i: f(x[i]), 1, n-1)) * dx
```

예를 들어 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cint_0%5E1x%5E2%5C%2Cdx)를 계산하려면 아래와 같이 코드를 작성하여 실행하면 된다.

```python
import numpy as np

summation = lambda f, n0, N: np.sum(f(np.arange(n0, N+1)))

def integral(f, a, b, n=10**6):
    x = np.linspace(a, b, n+1)
    dx = (b - a) / n
    return ((f(a) + f(b)) / 2 + summation(lambda i: f(x[i]), 1, n-1)) * dx

print(integral(lambda x: x**2, 0, 1))
```

> 0.33333333333350007

## Boole Formula

아래의 Boole 공식(Boole Formula)을 사용하면 더 작은 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20n)값으로 정확한 값을 얻을 수 있다.

![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5C%5C%5Cint_a%5Ebf%28x%29%5C%2Cdx%5Ccong%5Cleft%5B%2028f%28a%29%20-28f%28b%29%20&plus;128%5Csum_%7Bi%3D1%7D%5E%7Bn/2%7Df%28x_%7B2i-1%7D%29%20&plus;48%5Csum_%7Bi%3D1%7D%5E%7Bn/4%7Df%28x_%7B4i-2%7D%29%20&plus;56%5Csum_%7Bi%3D1%7D%5E%7Bn/4%7Df%28x_%7B4i%7D%29%20%5Cright%20%5D%5Cfrac%7Bdx%7D%7B90%7D%20%5C%5C%5Cleft%28dx%3D%5Cfrac%7Bb-a%7D%7Bn%7D%2C%5Cquad%20x_i%3Da&plus;i%5C%2Cdx%5Cright%29)

이 공식은 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20n)이 4의 배수일 때만 사용할 수 있다. 이 공식을 사용해서 `integral` 함수를 아래와 같이 정의할 수 있다.

```python
import numpy as np

summation = lambda f, n0, N: np.sum(f(np.arange(n0, N+1)))

def integral(f, a, b, n=1000):
    x = np.linspace(a, b, n+1)
    dx = (b - a) / n
    s1 = summation(lambda i: f(x[2*i-1]), 1, n//2)
    s2 = summation(lambda i: f(x[4*i-2]), 1, n//4)
    s3 = summation(lambda i: f(x[4*i]), 1, n//4)
    return ( 28*f(a) - 28*f(b) + 128*s1 + 48*s2 + 56*s3 ) * dx / 90
```

위 함수를 사용할 때 `n`을 입력하지 않으면 `n=1000`이 입력된다.

예를 들어 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cint_0%5E1x%5E2%5C%2Cdx)를 계산하려면 아래와 같이 코드를 작성하여 실행하면 된다.

```python
import numpy as np

summation = lambda f, n0, N: np.sum(f(np.arange(n0, N+1)))

def integral(f, a, b, n=1000):
    x = np.linspace(a, b, n+1)
    dx = (b - a) / n
    s1 = summation(lambda i: f(x[2*i-1]), 1, n//2)
    s2 = summation(lambda i: f(x[4*i-2]), 1, n//4)
    s3 = summation(lambda i: f(x[4*i]), 1, n//4)
    return ( 28*f(a) - 28*f(b) + 128*s1 + 48*s2 + 56*s3 ) * dx / 90

print(integral(lambda x: x**2, 0, 1))
```

> 0.3333333333333333

## NumPy의 trapz 함수를 이용한 적분

NumPy의 `trapz` 함수를 사용하여 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cint_0%5E1x%5E2%5C%2Cdx)의 사다리꼴 공식으로 구한 근사값을 구할 수 있다.

```python
import numpy as np

x = np.linspace(0, 1, 10**6+1)
print(np.trapz(x**2, x))
```

> 0.3333333333335

## SciPy의 quad 함수를 이용한 적분

`scipy.integrate.quad(f, a, b)`는 ![](http://latex.codecogs.com/png.latex?%5Cint_a%5Ebf%28x%29%5C%2Cdx)의 값과 오차로 이루어진 tuple을 출력한다.

```python
from scipy.integrate import quad

print(quad(lambda x: x**2, 0, 1))
```

> (0.33333333333333337, 3.700743415417189e-15)

```python
from scipy.integrate import quad

print(quad(lambda x: x**2, 0, 1)[0])
```

> 0.33333333333333337

## SciPy의 romberg 함수를 이용한 적분

`scipy.integrate.romberg(f, a, b)`는 ![](http://latex.codecogs.com/png.latex?%5Cint_a%5Ebf%28x%29%5C%2Cdx)의 값을 출력한다.

```python
from scipy.integrate import romberg

print(romberg(lambda x: x**2, 0, 1))
```

> 0.3333333333333333

## SciPy의 romb 함수를 이용한 적분

`scipy.integrate.romb(y, dx)`에서 y는 함수값으로 이루어진 array, dx는 간격이다. 아래는 이 함수를 사용해서 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cint_0%5E1x%5E2%5C%2Cdx)의 값을 출력하는 코드이다.

```python
import numpy as np
from scipy.integrate import romb

k = 7
n = 2**k
x = np.linspace(0, 1, n+1)
print(romb(x**2, 1/n))
```

> 0.3333333333333333

위에서 `x`는 반드시 ![](http://latex.codecogs.com/png.latex?2%5Ek&plus;1)개의 원소를 가지는 array를 사용해야 한다. 이 함수를 이용해서 `integral` 함수를 아래와 같이 정의할 수 있다.

```python
import numpy as np
from scipy.integrate import romb

def integral(f, a, b, k=7):
    n = 2**k
    x = np.linspace(a, b, n+1)
    return romb(f(x), (b - a) / n)
```

아래는 이 함수를 이용해서 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cint_0%5E1x%5E2%5C%2Cdx)의 값을 구하는 코드이다.

```python
import numpy as np
from scipy.integrate import romb

def integral(f, a, b, k=7):
    n = 2**k
    x = np.linspace(a, b, n+1)
    return romb(f(x), (b - a) / n)

print(integral(lambda x: x**2, 0, 1))
```

## 부정적분

**(※ 이 내용은 필수적인 내용은 아님.)**

변수값으로 이루어진 배열 `x`, 함수값으로 이루어진 배열 `y`를 인수로 받고 다음 적분값으로 이루어진 배열을 리턴하는 함수를 `integrate(y, x)`라고 하자.

![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cint_%7Bx_0%7D%5E%7Bx_i%7Df%28x%29%5C%2Cdx)

```python
import numpy as np

def integrate(y, x):
    n = len(x) - 1
    y1 = np.zeros(n+1)
    for i in range(1, n+1):
        y1[i] = y1[i-1]+(y[i-1]+y[i])/2
    return np.array(y1)
```

아래는 위에서 정의한 `integrate` 함수를 이용해서 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Ccos%20x)의 부정적분으로 이루어진 배열을 출력하고 부정적분의 그래프를 그리는 코드이다.

```python
import numpy as np
import matplotlib.pyplot as plt

def integrate(y, x):
    n = len(x) - 1
    y1 = np.zeros(n+1)
    for i in range(1, n+1):
        y1[i] = y1[i-1]+(y[i-1]+y[i])/2
    return np.array(y1)

x = np.linspace(0, 2*np.pi, 101)
y = np.cos(x)

y1 = integrate(y, x)
print(y1)

plt.plot(x, y1)
plt.show()
```

> [ 0.00000000e+00  9.99013364e-01  1.99408408e+00  2.98128506e+00  
  3.95672026e+00  4.91654010e+00  5.85695660e+00  6.77425837e+00  
  7.66482524e+00  8.52514254e+00  9.35181500e+00  1.01415801e+01  
  1.08913211e+01  1.15980789e+01  1.22590645e+01  1.28716691e+01  
  1.34334751e+01  1.39422653e+01  1.43960318e+01  1.47929838e+01  
  1.51315545e+01  1.54104080e+01  1.56284436e+01  1.57848008e+01  
  1.58788627e+01  1.59102580e+01  1.58788627e+01  1.57848008e+01  
  1.56284436e+01  1.54104080e+01  1.51315545e+01  1.47929838e+01  
  1.43960318e+01  1.39422653e+01  1.34334751e+01  1.28716691e+01  
  1.22590645e+01  1.15980789e+01  1.08913211e+01  1.01415801e+01  
  9.35181500e+00  8.52514254e+00  7.66482524e+00  6.77425837e+00  
  5.85695660e+00  4.91654010e+00  3.95672026e+00  2.98128506e+00  
  1.99408408e+00  9.99013364e-01 -6.10622664e-15 -9.99013364e-01  
 -1.99408408e+00 -2.98128506e+00 -3.95672026e+00 -4.91654010e+00  
 -5.85695660e+00 -6.77425837e+00 -7.66482524e+00 -8.52514254e+00  
 -9.35181500e+00 -1.01415801e+01 -1.08913211e+01 -1.15980789e+01  
 -1.22590645e+01 -1.28716691e+01 -1.34334751e+01 -1.39422653e+01  
 -1.43960318e+01 -1.47929838e+01 -1.51315545e+01 -1.54104080e+01  
 -1.56284436e+01 -1.57848008e+01 -1.58788627e+01 -1.59102580e+01  
 -1.58788627e+01 -1.57848008e+01 -1.56284436e+01 -1.54104080e+01  
 -1.51315545e+01 -1.47929838e+01 -1.43960318e+01 -1.39422653e+01  
 -1.34334751e+01 -1.28716691e+01 -1.22590645e+01 -1.15980789e+01  
 -1.08913211e+01 -1.01415801e+01 -9.35181500e+00 -8.52514254e+00  
 -7.66482524e+00 -6.77425837e+00 -5.85695660e+00 -4.91654010e+00  
 -3.95672026e+00 -2.98128506e+00 -1.99408408e+00 -9.99013364e-01  
  0.00000000e+00]

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-4-1.png)

아래는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Ccos%20x)에 위에서 정의한 `integrate` 함수를 두번 적용한 결과를 그래프로 그리는 코드이다.

```python
import numpy as np
import matplotlib.pyplot as plt

def integrate(y, x):
    n = len(x) - 1
    y1 = np.zeros(n+1)
    for i in range(1, n+1):
        y1[i] = y1[i-1]+(y[i-1]+y[i])/2
    return np.array(y1)

x = np.linspace(0, 2*np.pi, 101)
y = np.cos(x)

y1 = integrate(y, x)
y2 = integrate(y1, x)

plt.plot(x, y2)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-4-2.png)