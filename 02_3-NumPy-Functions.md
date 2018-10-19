[Mathematical functions](https://docs.scipy.org/doc/numpy/reference/routines.math.html)

* [Elementary Functions](#elementary-functions)
* [sum](#sum)
* [prod](#prod)
* [mean](#mean)
* [linspace](#linspace)
* [arange](#arange)
* [rand](#rand)
* [ranf, random, sample, random_sample](#ranf)
* [randint](#randint)
* [random_integers](#random_integers)
* [diff](#diff)
* [gradient](#gradient)
* [trapz](#trapz)

## Elementary Functions

`square`는 수 또는 array를 입력으로 받는다. 수를 입력받으면 제곱을 리턴하고, array를 입력받으면 각 원소의 제곱으로 이루어진 array를 리턴한다.

```python
>>> import numpy as np
>>> np.square(3)
9
>>> a = np.array([1, 2, 3])
>>> np.square(a)
array([1, 4, 9], dtype=int32)
```

`sqrt`는 제곱근을 리턴하는 함수이다. 아래의 함수들도 같은 방법으로 사용할 수 있다.  
`sin, cos, tan, arcsin, arccos, arctan, exp, log, log10, log2`

## sum
`sum` 함수는 array를 인수로 받아서 element의 합을 리턴한다.

```python
>>> import numpy as np
>>> a = np.array([1, 2, 3, 4])
>>> np.sum(a)
10
```

## prod
`prod` 함수는 array를 인수로 받아서 element의 곱을 리턴한다.

```python
>>> import numpy as np
>>> a = np.array([1, 2, 3, 4])
>>> np.prod(a)
24
```

## mean
`mean` 함수는 array를 인수로 받아서 원소들의 평균값을 리턴한다.

```python
>>> import numpy as np
>>> a = np.array([1, 2, 3, 4])
>>> np.mean(a)
2.5
```

## linspace
`np.linspace(a, b, n)`은 `a`부터 `b`까지 `n-1`등분하는 값들로 이루어진 array를 리턴한다.

```python
>>> import numpy as np
>>> a = np.linspace(0, 1, 11)
>>> a
array([0. , 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1. ])
```

## arange
`np.arange(a, b, c)`는 `a`부터 `b`까지 `c`씩 값이 증가하는 값들로 이루어진 array를 리턴한다. `b`는 포함하지 않는다.

```python
>>> import numpy as np
>>> a = np.arange(0, 1, 0.1)
>>> a
array([0. , 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9])
```

`np.arange(a, b)`는 `np.arange(a, b, 1)`과 같다. 즉, `a` 이상 `b` 미만의 정수로 이루어진 array를 리턴한다.

```python
>>> import numpy as np
>>> a = np.arange(5, 10)
>>> a
array([5, 6, 7, 8, 9])
```

`np.arange(a)`는 `np.arange(0, a)`와 같다. 즉, `0` 이상 `a` 미만의 정수로 이루어진 array를 리턴한다.

```python
>>> import numpy as np
>>> a = np.arange(10)
>>> a
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

## rand

`random.rand()`는 0과 1 사이의 임의의 수를 리턴한다.

```python
>>> import numpy as np
>>> np.random.rand()
0.6352494690503867
```

`random.rand(d)`는 d가 자연수일 때 0과 1 사이의 임의의 수로 이루어진 d차원 array를 리턴한다.

```python
>>> import numpy as np
>>> np.random.rand(10)
array([0.04846683, 0.73893149, 0.81261728, 0.08308334, 0.35796101,
       0.82135392, 0.25354089, 0.77879181, 0.84032777, 0.72779242])
```

`random.rand(d0, d1, ..., dn)`은 d0, d1, ..., dn이 양의 정수일 때 shape이 `(d0, d1, ..., dn)`이고 0과 1 사이의 임의의 수로 이루어진 array를 리턴한다.

```python
>>> import numpy as np
>>> np.random.rand(3, 4)
array([[0.47623797, 0.4588684 , 0.02267755, 0.45727426],
       [0.75927869, 0.25154394, 0.22738551, 0.9611903 ],
       [0.42942797, 0.12555459, 0.68298284, 0.33005533]])
```

## ranf

(`random.ranf`, `random.random`, `random.sample`, `random.random_sample`은 모두 같은 함수이다.)

`random.ranf()`는 0과 1 사이의 임의의 수를 리턴한다.

```python
>>> import numpy as np
>>> np.random.ranf()
0.6352494690503867
```

`random.ranf(size)`는 size가 자연수일 때 0과 1 사이의 임의의 수로 이루어진 d차원 array를 리턴한다.

```python
>>> import numpy as np
>>> np.random.ranf(10)
array([0.04846683, 0.73893149, 0.81261728, 0.08308334, 0.35796101,
       0.82135392, 0.25354089, 0.77879181, 0.84032777, 0.72779242])
```

`random.ranf(size)`은 size가 양의 정수로 이루어진 tuple일 때 (예를 들면 `size=(d0, d1, ..., dn)`) 0과 1 사이의 임의의 수로 이루어진 array를 리턴하고 size는 리턴될 array의 shape이 된다.

```python
>>> import numpy as np
>>> np.random.rand((3, 4))
array([[0.47623797, 0.4588684 , 0.02267755, 0.45727426],
       [0.75927869, 0.25154394, 0.22738551, 0.9611903 ],
       [0.42942797, 0.12555459, 0.68298284, 0.33005533]])
```

`random.rand`가 정수들을 인수로 받는다면 `random.ranf`는 정수들로 이루어진 tuple을 인수로 받는다는 차이가 있다.

## randint

`random.randint(a, b)`는 `a` 이상 `b` 미만인 임의의 정수를 리턴한다.

```python
>>> import numpy as np
>>> np.random.randint(0, 32)
16
```

`random.randint(a)`는 `random.randint(0, a)`와 같다. 즉 `0` 이상 `a` 미만인 임의의 정수를 리턴한다.

```python
>>> import numpy as np
>>> np.random.randint(10)
7
```

`size` 인수는 리턴될 array의 shape이 된다.

```python
>>> import numpy as np
>>> np.random.randint(10, size=10)
array([1, 8, 3, 5, 3, 3, 5, 3, 4, 5])
>>> np.random.randint(10, size=(3, 4))
array([[2, 8, 0, 5],
       [0, 1, 0, 0],
       [8, 0, 2, 8]])
```

## random_integers

`random.random_integers`는 `random.randint`와 거의 같지만 `randint`는 구간 [a, b), `random_integers`는 구간 [a, b]의 임의의 정수를 리턴한다는 차이가 있다.

`random.random_integers(a, b)`는 `a` 이상 `b` 이하인 임의의 정수를 리턴한다.

```python
>>> import numpy as np
>>> np.random.random_integers(0, 32)
16
```

`random.random_integers(a)`는 `random.random_integers(0, a)`와 같다. 즉 `0` 이상 `a` 이하인 임의의 정수를 리턴한다.

```python
>>> import numpy as np
>>> np.random.random_integers(10)
7
```

`size` 인수는 리턴될 array의 shape이 된다.

```python
>>> import numpy as np
>>> np.random.random_integers(10, size=10)
array([1, 8, 3, 5, 3, 3, 5, 3, 4, 5])
>>> np.random.random_integers(10, size=(3, 4))
array([[2, 8, 0, 5],
       [0, 1, 0, 0],
       [8, 0, 2, 8]])
```

## diff
`diff` 함수는 array를 인수로 받아서 이웃한 element의 차를 element로 갖는 array를 리턴한다.  

```python
>>> import numpy as np
>>> a = np.array([1, 2, 5, 10, 17])
>>> np.diff(a)
array([1, 3, 5, 7])
```

## gradient
`gradient`는 두 array를 인수로 받는다. 두번째 인수에 대한 첫번째 인수의 gradient를 리턴한다. 미분할 때 유용하게 쓰인다.

## trapz
`trapz`는 두 array를 인수로 받는다. 두번째 인수에 대한 첫번째 인수의 사다리꼴 공식으로 구한 적분의 근사값을 리턴한다.