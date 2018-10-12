* [1st Derivative](#1st-derivative)
* [2nd Derivative](#2nd-derivative)
* [NumPy의 gradient 함수를 이용한 미분](#numpy의-gradient-함수를-이용한-미분)
* [gradient 함수를 직접 정의하기](#gradient-함수를-직접-정의하기)

## 1st Derivative
함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f)의 도함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f%27)의 값은 근사적으로 아래 식과 같다.

![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f%27%20%28x%29%5Ccong%5Cfrac%7Bf%28x&plus;h%29-f%28x-h%29%7D%7B2h%7D)

이 값을 결정하는 것은 함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f), 변수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20x), ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20h)이다. 따라서 이것을 함수 `derivative(f, x, h)`로 정의하자.

```
derivative = lambda f, x, h=1e-5: (f(x+h) - f(x-h)) / (2*h)
```

위에서 `1e-5`는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%2010%5E%7B-5%7D)를 의미한다. `h=1e-5` 는 `h`를 입력하지 않으면 `h`에 `1e-5`를 입력한다는 뜻이다. `h`에 지나치게 작은 값을 입력하면 반올림으로 인해서 오차가 오히려 커질 수 있다.

예를 들어 함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f%28x%29%3Dx%5E2)의 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20x%3D3)에서의 도함수값을 구하려면 아래와 같은 코드를 실행하면 된다.

```
derivative = lambda f, x, h=1e-5: (f(x+h) - f(x-h)) / (2*h)
f = lambda x: x**2
print(derivative(f, 3))
```

> 6.000000000039306

구간 ![](http://latex.codecogs.com/png.latex?%5B0%2C1%5D)을 100등분하는 값들에서의 도함수값들로 이루어진 배열을 구하려면 아래와 같은 코드를 실행하면 된다.

```
import numpy as np

derivative = lambda f, x, h=1e-5: (f(x+h) - f(x-h)) / (2*h)

x = np.linspace(0, 1, 101)
f = lambda x: x**2
f1 = derivative(f, x)
print(f1)
```

> [0.   0.02 0.04 0.06 0.08 0.1  0.12 0.14 0.16 0.18 0.2  0.22 0.24 0.26  
 0.28 0.3  0.32 0.34 0.36 0.38 0.4  0.42 0.44 0.46 0.48 0.5  0.52 0.54  
 0.56 0.58 0.6  0.62 0.64 0.66 0.68 0.7  0.72 0.74 0.76 0.78 0.8  0.82  
 0.84 0.86 0.88 0.9  0.92 0.94 0.96 0.98 1.   1.02 1.04 1.06 1.08 1.1  
 1.12 1.14 1.16 1.18 1.2  1.22 1.24 1.26 1.28 1.3  1.32 1.34 1.36 1.38  
 1.4  1.42 1.44 1.46 1.48 1.5  1.52 1.54 1.56 1.58 1.6  1.62 1.64 1.66  
 1.68 1.7  1.72 1.74 1.76 1.78 1.8  1.82 1.84 1.86 1.88 1.9  1.92 1.94  
 1.96 1.98 2.  ]

아래는 Matplotlib를 이용해서 함수 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f%28x%29%3Dx%5E2)의 도함수의 그래프를 출력하는 코드이다.

```
import numpy as np
import matplotlib.pyplot as plt

derivative = lambda f, x, h=1e-5: (f(x+h) - f(x-h)) / (2*h)

x = np.linspace(-2, 2, 101)
f = lambda x: x**2
f1 = derivative(f, x)

plt.plot(x, f1)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-3-1.png)

## 2nd Derivative
함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f)의 이계 도함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f%27%27)의 값은 근사적으로 아래 식과 같다.

![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f%27%27%28x%29%5Ccong%5Cfrac%7Bf%28x&plus;h%29&plus;f%28x-h%29-2f%28x%29%7D%7Bh%5E2%7D)

이 값을 결정하는 것은 함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f), 변수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20x), ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20h)이다. 따라서 이것을 함수 `derivative2(f, x, h)`로 정의하자.

```
derivative2 = lambda f, x, h=1e-4: (f(x+h) + f(x-h) - 2*f(x)) / (h**2)
```

아래는 Matplotlib를 이용해서 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csin%20x)의 2계 도함수의 그래프를 출력하는 코드이다.

```
import numpy as np
import matplotlib.pyplot as plt

derivative2 = lambda f, x, h=1e-4: (f(x+h) + f(x-h) - 2*f(x)) / (h**2)

x = np.linspace(0, 2*np.pi, 101)
f2 = derivative2(np.sin, x)

plt.plot(x, f2)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-3-2.png)

## NumPy의 gradient 함수를 이용한 미분

NumPy의 `gradient` 함수를 사용하여 도함수값으로 이루어진 배열 `y1`을 생성할 수 있다.

```
import numpy as np

x = np.linspace(0, 2*np.pi, 101)
y = np.sin(x)
y1 = np.gradient(y, x)
print(y1)
```

> [ 9.99342156e-01  9.97370183e-01  9.91462045e-01  9.81641059e-01  
  9.67945985e-01  9.50430870e-01  9.29164838e-01  9.04231818e-01  
  8.75730207e-01  8.43772490e-01  8.08484788e-01  7.70006365e-01  
  7.28489080e-01  6.84096781e-01  6.37004664e-01  5.87398581e-01  
  5.35474305e-01  4.81436755e-01  4.25499195e-01  3.67882384e-01  
  3.08813709e-01  2.48526288e-01  1.87258047e-01  1.25250784e-01  
  6.27492132e-02  0.00000000e+00 -6.27492132e-02 -1.25250784e-01  
 -1.87258047e-01 -2.48526288e-01 -3.08813709e-01 -3.67882384e-01  
 -4.25499195e-01 -4.81436755e-01 -5.35474305e-01 -5.87398581e-01  
 -6.37004664e-01 -6.84096781e-01 -7.28489080e-01 -7.70006365e-01  
 -8.08484788e-01 -8.43772490e-01 -8.75730207e-01 -9.04231818e-01  
 -9.29164838e-01 -9.50430870e-01 -9.67945985e-01 -9.81641059e-01  
 -9.91462045e-01 -9.97370183e-01 -9.99342156e-01 -9.97370183e-01  
 -9.91462045e-01 -9.81641059e-01 -9.67945985e-01 -9.50430870e-01  
 -9.29164838e-01 -9.04231818e-01 -8.75730207e-01 -8.43772490e-01  
 -8.08484788e-01 -7.70006365e-01 -7.28489080e-01 -6.84096781e-01  
 -6.37004664e-01 -5.87398581e-01 -5.35474305e-01 -4.81436755e-01  
 -4.25499195e-01 -3.67882384e-01 -3.08813709e-01 -2.48526288e-01  
 -1.87258047e-01 -1.25250784e-01 -6.27492132e-02  8.88178420e-16  
  6.27492132e-02  1.25250784e-01  1.87258047e-01  2.48526288e-01  
  3.08813709e-01  3.67882384e-01  4.25499195e-01  4.81436755e-01  
  5.35474305e-01  5.87398581e-01  6.37004664e-01  6.84096781e-01  
  7.28489080e-01  7.70006365e-01  8.08484788e-01  8.43772490e-01  
  8.75730207e-01  9.04231818e-01  9.29164838e-01  9.50430870e-01  
  9.67945985e-01  9.81641059e-01  9.91462045e-01  9.97370183e-01  
  9.99342156e-01]

아래는 이것을 Matplotlib를 이용해서 그리는 코드이다. ([03-1 Function 4. Matplotlib를 이용해서 그래프 그리기](https://wikidocs.net/23044#_4) 참고)

```
import numpy as np
import matplotlib.pyplot as plt

x =  np.linspace(0, 2*np.pi, 101)
y = np.sin(x)
y1 = np.gradient(y, x)

plt.plot(x, y1)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-3-3.png)

아래는 이계 도함수값으로 이루어진 배열을 생성하고 Matplotlib를 이용해서 그리는 코드이다.

```
import numpy as np
import matplotlib.pyplot as plt

x =  np.linspace(0, 2*np.pi, 101)
y = np.sin(x)
y1 = np.gradient(y, x)
y2 = np.gradient(y1, x)

plt.plot(x, y2)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-3-4.png)

## gradient 함수를 직접 정의하기

**(※ 이 부분은 필수적인 내용은 아님.)**

NumPy의 `gradient` 함수는 아래 식을 이용해서 정의된다.

![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5C%5Ch_i%3Dx_%7Bi&plus;1%7D-x_i%20%5C%5C%5C%5Cf%27_0%3D%5Cfrac%7Bf%28x_1%29-x%28x_0%29%7D%7Bh_0%7D%20%5C%5C%5C%5Cf%27_i%3D%5Cfrac%7Bh_%7Bi-1%7D%5E2f%28x_%7Bi&plus;1%7D%29&plus;%28h_i%5E2-h_%7Bi-1%7D%5E2%29f%28x_i%29-h_i%5E2f%28x_%7Bi-1%7D%29%7D%7Bh_%7Bi-1%7Dh_i%28h_i&plus;h_%7Bi-1%7D%29%7D%5Cquad%5Cmathrm%7Bfor%7D%5Cquad0%3Ci%3Cn%20%5C%5C%5C%5C%5C%5Cf%27_n%3D%5Cfrac%7Bf%28x_n%29-x%28x_%7Bn-1%7D%29%7D%7Bh_%7Bn-1%7D%7D)

위 식을 이용해서 `derivative(y, x)`로 다시 정의하자.

```
import numpy as np
import matplotlib.pyplot as plt

def derivative(f, x):
    n = len(x) - 1
    h = np.diff(x)
    f1 = np.zeros(n+1)
    f1[0] = (f[1] - f[0]) / h[0]
    for i in range(1, n):
        f1[i] = (h[i-1]**2*f[i+1]+(h[i]**2-h[i-1]**2)*f[i]-h[i]**2*f[i-1])/(h[i-1]*h[i]*(h[i]+h[i-1]))
    f1[n] = (f[-1] - f[-2]) / h[-1]
    return np.array(f1)
```

아래는 위에서 정의한 `derivative` 함수를 이용해서 도함수값으로 이루어진 배열을 생성하고 Matplotlib를 이용해서 그리는 코드이다.
```
import numpy as np
import matplotlib.pyplot as plt

def derivative(f, x):
    n = len(x) - 1
    h = np.diff(x)
    f1 = np.zeros(n+1)
    f1[0] = (f[1] - f[0]) / h[0]
    for i in range(1, n):
        f1[i] = (h[i-1]**2*f[i+1]+(h[i]**2-h[i-1]**2)*f[i]-h[i]**2*f[i-1])/(h[i-1]*h[i]*(h[i]+h[i-1]))
    f1[n] = (f[-1] - f[-2]) / h[-1]
    return np.array(f1)

x = np.linspace(0, 2*np.pi, 101)
y = np.sin(x)
y1 = derivative(y, x)

plt.plot(x, y1)
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-3-5.png)