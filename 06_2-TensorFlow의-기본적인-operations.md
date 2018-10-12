[ML lab 01 - TensorFlow의 설치및 기본적인 operations](https://www.youtube.com/watch?v=-57Ne86Ia8w&feature=youtu.be)

* [Hello world](#hello-world)
* [Addition](#addition)
* [텐서 (Tensor)](#tensor)
* [자료형 (Data Type)](#data-type)

# Hello world
프로그래밍 언어를 처음 배울 때는 `Hello, world!`를 출력하는 프로그램을 첫번째로 만들어 보는 것이 암묵적인 룰이다. 아래는 TensorFlow를 이용해서 `Hello, TensorFlow!`를 출력하는 코드이다.

```python
import tensorflow as tf

hello = tf.constant("Hello, TensorFlow!")
sess = tf.Session()
print(sess.run(hello))
```

> b'Hello, TensorFlow!'

# Addition
아래는 3+4를 계산하고 그 결과를 출력하는 코드이다.

```python
import tensorflow as tf

node1 = tf.constant(3)
node2 = tf.constant(4)
node3 = tf.add(node1, node2)

sess = tf.Session()

print(sess.run(node3))
```

> 7

위 코드에서는 더해지는 두 값을 `constant` 함수로 지정했다. 아래 코드에서는 두 값을 미리 지정하지 않고 `placeholder` 함수를 이용해서 `sess.run`의 `feed_dict` 인수로 지정한다.

```python
import tensorflow as tf

node1 = tf.placeholder(tf.int32)
node2 = tf.placeholder(tf.int32)
node3 = tf.add(node1, node2)

sess = tf.Session()

print(sess.run(node3, feed_dict={node1: 3, node2: 4}))
```

> 7
# Tensor
**텐서(Tensor)**는 `[1, 2, 3]`, `[[1, 2, 3], [4, 5, 6]]`, `[[[1, 2, 3]], [[7, 8, 9]]]`와 같은 배열(array)로 나타낸다.  
텐서의 **rank**는 array의 차원을 의미한다. **shape**는 각 차원의 element의 갯수를 array로 나타낸 것이다. 아래 표는 각 rank에 해당하는 tensor의 python example과 shape를 나타낸 것이다.

| Rank | Python example | Shape |
| :-: | :-: | :-: |
| 0 | 483 | [] |
| 1 | [1, 2, 3, 4, 5] | [5] |
| 2 | [ [1, 2, 3], [4, 5, 6] ] | [2, 3] |
| 3 | [ [ [1, 2], [3, 4] ], [ [5, 6], [7, 8] ] ] | [2, 2, 2] |

# Data Type
`tf.int32`는 32 bit의 부호를 갖는 정수 자료형을 의미한다. 이외에도 `tf.int8`, `tf.int16`, `tf.int64`의 정수 자료형이 있다. 부동소수점(실수) 자료형은 `tf.float32`, `tf.float64`가 있다. 정수 자료형은 `tf.int32`, 부동소수점 자료형은 `tf.float32`가 기본적으로 사용된다.

정수 자료형끼리 나눗셈을 하면 결과도 정수가 된다. 예를 들면 `7 / 2`의 정수 나눗셈 결과는 `3.5`가 아닌 `3`이다. 따라서 나눗셈을 하거나 평균을 구해야 한다면 `7`, `2` 대신 `7.0`, `2.0`과 같이 소수점을 사용하여 표기하는 것이 좋다.