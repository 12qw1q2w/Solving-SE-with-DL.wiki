아래는 TensorFlow를 이용해서 Infinite Square Well의 바닥상태 에너지를 구하고 상태함수를 그리는 코드이다.  
※ 프로그램을 도중에 멈추고 싶으면 Shell에서 `Ctrl`+`C`를 누르면 된다.

[03_ground_state.py](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/master/03_ground_state.py)  
```python
import tensorflow as tf
import numpy as np
import matplotlib.pyplot as plt

N = 100

summation = lambda n0, N, f: sum([f(n) for n in range(n0, N+1)])

def derivative(f, x):
    n = len(x) - 1
    h = (x[-1] - x[0]) / n
    f1 = [0 for i in range(n+1)]
    f1[0] = ( f[1] - f[0] ) / h
    for i in range(1, n):
        f1[i] = (f[i+1] - f[i-1]) / (2*h)
    f1[n] = ( f[-1] - f[-2] ) / h
    return np.array(f1)

def integral(y, x):
    n = len(x) - 1
    dx = (x[-1] - x[0]) / n
    return ((y[0] - y[-1]) / 2 + summation(1, n, lambda i: y[i])) * dx

def energy(V, psi, x):
    psi = [psi[i] for i in range(len(x))]
    psi1 = derivative(psi, x)
    psi2 = derivative(psi1, x)
    return integral(psi*(- psi2*psi/2+V*psi), x)

x = np.linspace(0, 1, N+1)
V = (lambda x: np.zeros_like(x))(x)
psi = tf.Variable(np.ones(len(x)))
Energy = energy(V, psi, x)

optimizer = tf.train.GradientDescentOptimizer(learning_rate=1/(2*N))
train = optimizer.minimize(Energy)
boundary_condition_0 = tf.assign(psi[0], 0)
boundary_condition_1 = tf.assign(psi[-1], 0)
normalization = tf.assign(psi, psi / tf.sqrt(integral(psi*psi, x)))

sess = tf.Session()
sess.run(tf.global_variables_initializer())

for step in range(1001):
    sess.run(boundary_condition_0)
    sess.run(boundary_condition_1)
    sess.run(normalization)
    sess.run(train)
    if step % 10 == 0:
        print(step, sess.run(Energy))
    if step % 100 == 0:
        plt.plot(x, np.sqrt(2)*np.sin(np.pi*x))
        plt.plot(x, sess.run(psi))
        plt.show()

print(sess.run(Energy))
print(np.pi**2/2)
```

training을 1000번 하고 나면 아래와 같이 이미 알고 있는 파동함수(파란색)와 프로그램으로 구한 파동함수(주황색)의 그래프가 출력된다.

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/07-3.png)

전체적인 모양은 비슷하지만 정확히 일치하지 않는다. 그리고 계산결과(첫번째 줄)와 이미 알고 있는 값(두번째 줄)이 출력되면서 프로그램이 종료된다.

> 4.966762820175403  
4.934802200544679

계산 결과가 이미 알고 있는 값보다 0.03정도 크게 나타났다.

에너지와 파동함수의 오차를 해결하려면 미분과 적분을 구하는 방식을 개선해야 할 필요가 있다. 위 프로그램에서 미분을 구할 때 양 끝점에서 2점 공식을, 그 외의 점에서는 3점 공식을 사용하는데, 양 끝점에서 2점 공식을 이용하는 것이 오차의 주요 원인으로 생각된다.

**오차를 줄일 수 있는 아이디어가 있다면 [Issue](https://github.com/12qw1q2w/Solving-SE-with-ML/issues/3)에 알려주시기 바랍니다.**