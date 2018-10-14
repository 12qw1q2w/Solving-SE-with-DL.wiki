아래의 식을 파이썬 코드로 작성하려고 한다.

![](http://latex.codecogs.com/png.latex?%5Cbg_white%20%5Csum_%7Bn%3Dn_0%7D%5E%7BN%7Df%28n%29)

이 값을 결정하는 것은 함수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B80%7D%20%5Cbg_white%20f)와 정수 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B80%7D%20%5Cbg_white%20n_0), ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B80%7D%20%5Cbg_white%20N)이다. 따라서 이 식을 `summation(f, n0, N)`으로 정의하자. 이 함수는 아래와 같이 정의할 수 있다.

```python
def summation(f, n0, N):
    s = 0
    for n in range(n0, N+1):
        s += f(n)
    return s
```

예를 들어 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csum_%7Bn%3D1%7D%5E%7B10%7Dn)을 계산하고 출력하려면 아래의 코드를 작성하고 실행하면 된다.

```python
import numpy as np

def summation(f, n0, N):
    s = 0
    for n in range(n0, N+1):
        s += f(n)
    return s

print(summation(lambda n: n, 1, 10))
```

Python에서 실행하면 55가 출력된다.


NumPy의 `arange`와 `sum`을 이용해서 `summation`을 아래와 같이 정의할 수 있다. (NumPy의 `arange`와 `sum` 함수에 관해서는 [02_3 NumPy Functions](https://github.com/12qw1q2w/Solving-SE-with-ML/wiki/02_3-NumPy-Functions) 참고)

```python
import numpy as np

summation = lambda f, n0, N: np.sum(f(np.arange(n0, N+1)))
```

예를 들어 ![](http://latex.codecogs.com/gif.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csum_%7Bn%3D1%7D%5E%7B10%7Dn)을 계산하고 출력하려면 아래의 코드를 작성하고 실행하면 된다.

```python
import numpy as np

summation = lambda f, n0, N: np.sum(f(np.arange(n0, N+1)))

print(summation(lambda n: n, 1, 10))
```

Python에서 실행하면 55가 출력된다.