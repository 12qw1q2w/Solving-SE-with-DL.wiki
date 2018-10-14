* [함수 정의하기](#함수-정의하기)
* [함수를 배열로 나타내기](#함수를-배열로-나타내기)
* [Matplotlib를 이용해서 그래프 그리기](#matplotlib를-이용해서-그래프-그리기)
* [gnuplot을 이용해서 그래프 그리기](#gnuplot을-이용해서-그래프-그리기)

## 함수 정의하기
예를 들어 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B80%7D%20%5Cbg_white%20f%28x%29%3D2x&plus;1)은 아래와 같이 정의할 수 있다.

```python
def f(x):
    return 2*x + 1
```

`def`와 `return`만으로 이루어진 함수는 아래와 같이 `lambda`를 사용해서 한 줄로 정의할 수 있다.

```python
f = lambda x: 2*x + 1
```

![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20f%28x%2C%5C%3By%2C%5C%3Bz%29%3Dx&plus;y&plus;z)와 같은 다변수 함수도 정의할 수 있다.

```python
def f(x, y, z):
    return x + y + z
```

또는

```python
f = lambda x, y, z: x + y + z
```

`numpy` 모듈을 불러들이면 삼각함수, 지수함수 등의 특수함수를 사용할 수 있다.

```python
import numpy as np

f1 = lambda x: np.sin(x) + np.cos(x)
f2 = lambda x: np.tan(x) + np.exp(x)
```

## 함수를 배열로 나타내기

함수의 그래프를 그리거나 수치계산을 할 때 함수를 변수값으로 이루어진 배열과 함수값으로 이루어진 배열로 바꿔야 할 때가 있다. 여기서는 NumPy 라이브러리를 사용한다.

우선 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20dx%3D%5Cfrac%7Bb-a%7D%7Bn%7D%2C%5Cquad%20x_i%3Da&plus;i%5C%2Cdx)가 되도록 하는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20x_i)들로 이루어진 배열을 생성해야 한다. 이것은 `numpy`의 `linspace` 함수를 이용하면 된다. (`linspace` 함수에 관해서는 [02_3 NumPy Functions](https://github.com/12qw1q2w/Solving-SE-with-DL/wiki/02_3-NumPy-Functions#linspace) 참고)

예를 들어 구간 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5B0%2C%5C%3B1%5D)를 100등분해서 얻은 숫자들을 원소로 갖는 배열을 아래와 같이 구할 수 있다.

```python
import numpy as np
    
x = np.linspace(0, 1, 101)
print(x)
```

> [0.   0.01 0.02 0.03 0.04 0.05 0.06 0.07 0.08 0.09 0.1  0.11 0.12 0.13  
 0.14 0.15 0.16 0.17 0.18 0.19 0.2  0.21 0.22 0.23 0.24 0.25 0.26 0.27  
 0.28 0.29 0.3  0.31 0.32 0.33 0.34 0.35 0.36 0.37 0.38 0.39 0.4  0.41  
 0.42 0.43 0.44 0.45 0.46 0.47 0.48 0.49 0.5  0.51 0.52 0.53 0.54 0.55  
 0.56 0.57 0.58 0.59 0.6  0.61 0.62 0.63 0.64 0.65 0.66 0.67 0.68 0.69  
 0.7  0.71 0.72 0.73 0.74 0.75 0.76 0.77 0.78 0.79 0.8  0.81 0.82 0.83  
 0.84 0.85 0.86 0.87 0.88 0.89 0.9  0.91 0.92 0.93 0.94 0.95 0.96 0.97  
 0.98 0.99 1.  ]

아래와 같이 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f%28x_i%29)들로 이루어진 배열을 만들 수 있다. 아래에서는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20f%28x%29%3Dx%5E2)이라고 하였다.

```python
import numpy as np

x = np.linspace(0, 1, 101)
f = lambda x: x**2
print(f(x))
```

> [0.000e+00 1.000e-04 4.000e-04 9.000e-04 1.600e-03 2.500e-03 3.600e-03  
 4.900e-03 6.400e-03 8.100e-03 1.000e-02 1.210e-02 1.440e-02 1.690e-02  
 1.960e-02 2.250e-02 2.560e-02 2.890e-02 3.240e-02 3.610e-02 4.000e-02  
 4.410e-02 4.840e-02 5.290e-02 5.760e-02 6.250e-02 6.760e-02 7.290e-02  
 7.840e-02 8.410e-02 9.000e-02 9.610e-02 1.024e-01 1.089e-01 1.156e-01  
 1.225e-01 1.296e-01 1.369e-01 1.444e-01 1.521e-01 1.600e-01 1.681e-01  
 1.764e-01 1.849e-01 1.936e-01 2.025e-01 2.116e-01 2.209e-01 2.304e-01  
 2.401e-01 2.500e-01 2.601e-01 2.704e-01 2.809e-01 2.916e-01 3.025e-01  
 3.136e-01 3.249e-01 3.364e-01 3.481e-01 3.600e-01 3.721e-01 3.844e-01  
 3.969e-01 4.096e-01 4.225e-01 4.356e-01 4.489e-01 4.624e-01 4.761e-01  
 4.900e-01 5.041e-01 5.184e-01 5.329e-01 5.476e-01 5.625e-01 5.776e-01  
 5.929e-01 6.084e-01 6.241e-01 6.400e-01 6.561e-01 6.724e-01 6.889e-01  
 7.056e-01 7.225e-01 7.396e-01 7.569e-01 7.744e-01 7.921e-01 8.100e-01  
 8.281e-01 8.464e-01 8.649e-01 8.836e-01 9.025e-01 9.216e-01 9.409e-01  
 9.604e-01 9.801e-01 1.000e+00] 
 
## Matplotlib를 이용해서 그래프 그리기
 
 아래는 위의 방법으로 얻은 배열을 Matplotlib를 이용해서 그래프를 출력하는 코드이다. 여기서는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csin%20x)를 구간 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5B0%2C%5C%3B2%5Cpi%5D)에서 그릴 것이다.
 
```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2*np.pi, 101)
plt.plot(x, np.sin(x))
plt.show()
```

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-1-1.png)

## gnuplot을 이용해서 그래프 그리기

**(※ 이 부분은 필수적인 내용이 아님.)**

gnuplot을 이용해서 그래프로 그리기 위해서는 데이터 파일을 작성해야 한다. 예를 들어 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20f%28x%29%3D2x)를 구간 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B80%7D%20%5Cbg_white%20%5B-1%2C%5C%3B1%5D)에서 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B80%7D%20%5Cbg_white%20dx%3D0.1) 간격으로 그리려면 아래와 같은 내용이 저장된 텍스트 파일이 필요하다.

>-1.0 -2.0  
-0.9 -1.8  
-0.8 -1.6  
-0.7 -1.4  
-0.6 -1.2  
-0.5 -1.0  
-0.4 -0.8  
-0.3 -0.6  
-0.2 -0.4  
-0.1 -0.2  
0.0 0.0  
0.1 0.2  
0.2 0.4  
0.3 0.6  
0.4 0.8  
0.5 1.0  
0.6 1.2  
0.7 1.4  
0.8 1.6  
0.9 1.8  
1.0 2.0  

구간의 길이가 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cnormal%20b-a=2)이고 간격이 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cnormal%20dx=0.1)이므로 양 끝점을 포함하면 총 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cnormal%20N=21)개의 데이터가 필요하다.

함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cnormal%20f)를 구간 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cnormal%20[a,\;b])에서 등간격으로 양 끝점을 포함한 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20N)개의 데이터 파일을 작성하려면 아래의 함수를 사용하면 된다.

```python
import numpy as np

def writeFunction(file_name, f, a, b, N=100):
    x = np.linspace(a, b, N)
    with open(file_name, 'w') as g:
        for i in range(N):
            g.write(f"{x[i]} {f(x[i])}\n")
```

예를 들어 `square.txt`라는 파일에 함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20f%28x%29%3Dx%5E2)를 구간 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20[-2,\;2])에서 등간격으로 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20N%3D100)개의 데이터를 작성하고 싶다면 아래와 같은 프로그램을 작성하면 된다.

```python
import numpy as np

def writeFunction(file_name, f, a, b, N=100):
    x = np.linspace(a, b, N)
    with open(file_name, 'w') as g:
        for i in range(N):
            g.write(f"{x[i]} {f(x[i])}\n")

f = lambda x: x**2
writeFunction("square.txt", f, -2, 2)
```

위 프로그램을 저장하고 실행시키면 같은 폴더에 `"square.txt"` 라는 이름의 텍스트 파일이 생성되었을 것이다.  
이것을 `gnuplot`으로 그리면 아래와 같은 그래프를 얻을 수 있다. ([04_3 gnuplot 사용법](https://github.com/12qw1q2w/Solving-SE-with-ML/wiki/04_3-gnuplot-%EC%82%AC%EC%9A%A9%EB%B2%95) 참고)

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/05-1-2.png)