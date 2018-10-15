1. Python 3.6.6 (64-bit)를 설치한다. ([01_1 Install Python](https://github.com/12qw1q2w/Solving-SE-with-ML/wiki/01_1-Install-Python) 참고) Python이 다른 버전이거나 64 bit용이 아닌 경우 TensorFlow가 설치되지 않을 수 있다.

1. [Microsoft Visual C++ 2015 Redistributable Update 3](https://www.microsoft.com/en-us/download/confirmation.aspx?id=53587)을 설치한다. 이것을 설치하지 않으면 `tensorflow`모듈을 사용할 수 없다.

1. 명령 프롬포트를 실행한다. 명령 프롬포트는 `윈도우`+`R`을 누르고 `cmd`를 입력 후 확인 버튼을 누르면 실행된다.

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/06-1-1.png)

3) `python -m pip install --upgrade pip`를 입력하고 `Enter`키를 누르면 `pip`가 최신 버전으로 업그레이드된다.

4) 명령 프롬포트에 `pip install --upgrade tensorflow`라고 입력하고 `Enter`키를 누르면 설치가 진행된다.

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/06-1-2.png)

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/06-1-3.png)

5) Python 3.6 (64-bit)을 실행한 후 `import tensorflow as tf`를 입력하고 `Enter`키를 누른 후 잠시 기다린다.

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/06-1-4.png)

6) `tf.__version__`을 입력하고 `Enter`키를 눌렀을 때 아래와 같이 TensorFlow의 버전이 출력되면 TensorFlow가 정상적으로 설치된 것이다.

![](https://github.com/12qw1q2w/Solving-SE-with-ML/blob/image/06-1-5.png)