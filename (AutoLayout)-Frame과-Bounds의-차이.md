# 1. (AutoLayout) Frame과 Bounds란?

Frame과 Bounds는 View의 크기나 좌표를 변경할 때 사용되는, 

UIView의 Instance Property 이다.

그렇다면 둘 중 무엇을 언제 사용해야 하는 것일까?

Frame과 Bounds의 대해 살펴보며 알아보도록하자.

### 1-1. Frame이란?

SuperView(상위 뷰)의 좌표 시스템 안에서 View의 위치와 크기를 나타내는 것.

### 1-2. Bounds란?

자신만의 좌표 시스템 안에서 View의 위치와 크기를 나타내는 것.

# 2. Frame과 Bounds의 차이

### 2-1. 좌표 시스템 비교

Frame과 Bounds의 대해 간단하게 설명할 때에도 나와있듯이,

둘의 좌표 시스템에는 차이가 있다.

Frame의 경우에는 SuperView의 좌표시스템 안에서 View의 위치와 크기를 조정하고,

Bounds의 경우에는 무엇에게도 구애받지 않고 자신만의 좌표시스템 안에서 View의 위치와 크기를 조정한다.

이게 무슨 말일까?

그림을 통해 알아보자.

## Frame의 좌표 시스템

<img src="https://ifh.cc/g/oqPBZM.png" width="250" height="400">

#### < 그림 1 >

그림 1에서 SuperView의 Frame Origin 좌표는 (0,0)이고,

View의 Frame Origin 좌표는 (60,60)이다.

<img src="https://ifh.cc/g/bBcYO0.png" width="250" height="400">

#### < 그림 2 >

그림 1에서 View의 Frame Origin의 좌표를 (0,0)으로 바꿔주면

View의 위치가 그림 2처럼 이동한다.

그 이유는 View의 Frame Origin 좌표가 SuperView를 기준으로 하고 있기 때문이다.

여기서 SuperView의 Frame Origin 좌표를 아무렇게나 변경해도,

View의 Frame Origin 좌표는 변하지 않는다. 

## Bounds의 좌표 시스템

<img src="https://ifh.cc/g/GLyfqT.png" width="250" height="400">

#### < 그림 1 >

Bounds의 좌표에 따른 View의 위치변경은 다소 어려울 수 있기에,

이해를 돕기 위하여 배경을 만들었다.

만약 Frame의 측면에서 본다면, 

그림 1에서 SuperView의 Frame Origin 좌표가 (0,0)일 때,

View의 Frame Origin 좌표는 (10,40)정도일 것이다.

하지만 Bounds의 관점에서보면 좌표는 오로지 본인을 기준으로 하기 때문에,

그림 1에서 SuperView와 View의 Bounds Origin 좌표는 모두 (0,0)이다.

<img src="https://ifh.cc/g/xFAsTn.png" width="250" height="400">

#### < 그림 2 >

그림 2를 언뜻 보면 그림 1에서 View의 좌표를 변경해줬을거라는 생각이 들 것이다.

하지만 아이러니하게도, 그림 2에서 보이는 것은 그림 1에서 SuperView의 Bounds Origin 좌표를 (10,40)으로 변경해준 것이다.

엥? SuperView의 좌표를 변경해줬는데 어째서 View의 위치가 이동한 것일까?

그것은 Bounds의 좌표를 변경하는 것은 해당 View가 변경한 만큼 이동하는 것이 아니라,

변경한 좌표에다가 해당 View를 새로 그리는 개념이기 때문이다.

그래도 새로 그리는거면 SuperView의 위치가 바뀌어야 하는게 아닌가?

SuperView의 위치가 바뀌지 않은 이유는,

그림 2에서 SuperView의 Bounds Origin 좌표를 바꿔줬지만,

BackGround와는 상관이 없으므로,

BackGround를 기준으로 한 Superview의 위치에는 변함이 없기 때문이다.

아래에 그림에서는 Bounds의 이동원리를 보여준다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Ft1.daumcdn.net%2Fcfile%2Ftistory%2F991CFF3359B230211F" width="250" height="400">

<출처: [Zedd님 블로그](https://zeddios.tistory.com/203)>

### 2-2. 크기 비교

Frame과 Bounds은 크기 또한 차이가 있다.

<img src="https://user-images.githubusercontent.com/35067611/104597528-ca200780-56b8-11eb-911a-534b0350f258.png" width="500" height="400">

위의 오른쪽 그림은 위의 왼쪽 그림을 회전시킨 상태이다.

#### < Frame >

여기서 Frame의 경우 왼쪽 그림일 때와 오른쪽 그림일 떄의 크기가 다르다.

그 이유는 Frame의 크기는 정확히 말하자면 View의 크기가 아니라,

View를 감쌀 수 있는 사각형의 크기이기 때문이다.

따라서 'Frame의 크기' = '빨간색 선으로 그어진 사각형의 크기'이다.

#### < Bounds >

반면에 Bounds의 크기는 왼쪽 그림일 때나 오른쪽 그림일 때나 크기가 같다.

그 이유는 Bounds의 크기는 해당 View 자체의 크기이기 때문이다.

따라서 'Bounds의 크기' = '주황색 영역의 View 자체의 크기'이다.

# 3. 정리

그렇다면 언제 무엇을 써야하는 것일까?

Frame: View의 위치나 크기를 설정할 때.

Bounds: View의 내부에 그림을 그리거나, Transformation 이후 View 자체의 크기를 알고 싶을 때.




