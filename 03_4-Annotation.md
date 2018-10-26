* [제목 추가](#제목-추가)
* [레이블 추가](#레이블-추가)
* [텍스트 추가](#텍스트-추가)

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