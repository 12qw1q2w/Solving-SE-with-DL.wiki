퍼텐셜 에너지 함수 ![](https://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20V%28x%29)가 주어졌을 때 우리는 아래의 에너지 ![](https://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20%5Cleft%3CE%5Cright%3E)를 최소화하는 상태함수 ![](https://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20%5Cpsi)를 구하고자 한다.

![](https://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20%5Cleft%3CE%5Cright%3E%3D%5Cint_0%5E1%5Cleft%5B-%5Cfrac12%5Cfrac%7Bd%5E2%5Cpsi%7D%7Bdx%5E2%7D%5Cpsi%28x%29&plus;V%28x%29%5Cpsi%28x%29%5E2%20%5Cright%20%5Ddx)

Linear Regression도 이와 비슷한 과정을 거친다. Linear Regression은 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%28x_1%2C%5C%3By_1%29%2C%5C%3B%28x_2%2C%5C%3By_2%29%2C%5C%3B%5Ccdots%2C%5C%3B%28x_n%2C%5C%3By_n%29)와 같은 데이터가 주어졌을 때 아래의 cost를 최소화 하는 hypothesis ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20H%28x%29%3DWx&plus;b)를 찾는 것이다.

![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Csmall%20%5Cmathrm%7Bcost%7D%3D%5Cfrac1n%5Csum_%7Bi%3D1%7D%5En%28H%28x_i%29-y_i%29%5E2%3D%5Cfrac1n%5Csum_%7Bi%3D1%7D%5En%28Wx_i&plus;b-y_i%29%5E2)

아래 동영상에서는 위 식을 최소화하는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20W), ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20b)의 값을 찾는 프로그램을 TensorFlow로 구현하는 과정을 설명한다.

[ML lab 02 - TensorFlow로 간단한 linear regression을 구현](https://www.youtube.com/watch?v=mQGwjrStQgg&feature=youtu.be)

아래 코드는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20%5Cmathrm%7Bcost%7D)를 최소화하는 ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20W), ![](http://latex.codecogs.com/png.latex?%5Cdpi%7B100%7D%20%5Cbg_white%20b)를 찾는 프로그램을 TensorFlow로 구현한 것이다.

```python
import tensorflow as tf

# X and Y data
x_train = [1.0, 2.0, 3.0]
y_train = [1.0, 2.0, 3.0]

W = tf.Variable(tf.random_normal([1]), name='weight')
b = tf.Variable(tf.random_normal([1]), name='bias')

# Our hypothesis XW+b
hypothesis = x_train * W + b

# cost/loss function
cost = tf.reduce_mean(tf.square(hypothesis - y_train))

# Minimize
optimizer = tf.train.GradientDescentOptimizer(learning_rate=0.01)
train = optimizer.minimize(cost)

#Launch the graph in a session.

sess = tf.Session()
# Initializes global variables in the graph.
sess.run(tf.global_variables_initializer())

# Fit the line
for step in range(2001):
    sess.run(train)
    if step % 20 == 0:
        print(step, sess.run(cost), sess.run(W), sess.run(b))
```

`Variable`은 TensorFlow가 자체적으로 변경시킬 수 있는 값이다. 초기값을 인수로 받는다.  
`random_normal`은 난수로 이루어진 텐서를 리턴한다. 리턴되는 텐서의 shape을 인수로 받는다.  
`square`은 텐서를 인수로 받아 각 원소의 제곱을 원소로 갖는 텐서를 리턴한다.  
`reduce_mean`은 텐서를 인수로 받아 원소들의 평균을 리턴한다.

아래 부분에서는 `optimizer`를 정의하고 최소화하고 싶은 값을 지정해준다.

```python
optimizer = tf.train.GradientDescentOptimizer(learning_rate=0.01)
train = optimizer.minimize(cost)
```

`Variable`을 사용할 때는 반드시 `sess.run(tf.global_variables_initializer())`를 실행해야 한다.

아래 부분은 `train`을 2000번 실행시키는 코드이다.

```python
for step in range(2001):
    sess.run(train)
```

아래 부분은 20번 실행될 때마다 `step`, `cost`, `W`, `b`의 값을 출력하는 코드이다.

```python
    if step % 20 == 0:
        print(step, sess.run(cost), sess.run(W), sess.run(b))
```