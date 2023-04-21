# 1. RxSwift, Combine은 무엇인가?

RxSwift와 Combine 모두 비동기 프로그래밍 프레임워크이다.

비슷한듯 다른 두 가지 프레임워크에 대해 자세히 알아보자.

### 1-1. RxSwift란?

Reactive eXtension + Swift의 합성어로 이루어진 용어이며, 

관찰 가능한 시퀀스를 사용하여 비동기 및 이벤트 기반 프로그램을 구성하기 위한 라이브러리이다.

### 1-2. Combine이란?

시간 경과에 따라 변경되는 값을 내보내는 Publisher와 이를 수신하는 Subscriber로, 

시간 경과에 따른 값 처리를 위한 선언적 Swift API이다.

# 2. RxSwift와 Combine의 구성 요소

## 2-1. RxSwift의 구성 요소

### - Observable:

Observable이란 여러 이벤트들을 생성할 수 있는 대상을 의미한다.

swift에서 제공하는 sequence와 동일한 역할을 하는데,

sequence는 요소들을 하나씩 순회할 수 있는 타입을 의미한다.

### - Operator:

observable의 이벤트를 입력받아서 결과로 출력해내는 연산자이며,

다양한 형태로 값을 걸러내거나 변환, 합침을 통해 원하는 형태로 만들 수 있는 역할을 한다. 

### - Scheduler:

scheduler은 Reactive eXtension의 dispatchqueue라고 생각하면 된다.

## 2-2. Combine의 구성 요소

### - Publisher:

Publisher는 하나 혹은 여러 개의 Subscriber 객체에,

시간이 흐름에 따라 값을 내보낼 수 있는 타입을 선언하기 위한 프로토콜이다.

Output, Failure 타입이 제네릭으로 구현되어 있으며,

Future, Just, Deferred, Empty, Fail, Record와 같은 

Publisher프로토콜을 준수하는 Struct, Class들을 구현해뒀습니다.

### - Subscriber:

Subscriber는 Publisher에게 값을 받을 수 있는 타입을 선언하기 위한 프로토콜이며,

Input, Failure 타입이 제네릭으로 구현되어 있다.

### - Operator:

Operator는 Publisher를 반환하는 Publisher 프로토콜에 정의된 메서드들이며,

여러 종류의 Operator를 Combine하여 사용하고 Publisher가 내보내는 값을 처리한다.

Upstream, DownStream이라고 하는 Input, Output을 가지고 있다.

### - Subscription:   

Subscription은 Publisher와 Subscriber의 연결을 나타내는 프로토콜이다.

간단히 말하자면 Publisher + Operator + Subscriber로 이루어진 하나의 작업이 Subscription이다.

# 3. 정리

Combine은 애플에서 직접 만든 프레임워크이며, 기존 RxSwift의 장점들을 대부분 가지고 있다.

또한 성능이나 스펙 또한 RxSwift보다 우수하다.

그렇다면 Combine만 공부를 하면 되는 것일까?

그건 아니다. 

물론 대부분의 iOS개발자들의 의견을 들어보면,

Combine이 RxSwift보다 성능이나 스펙이 우수하다고 생각하고 점차 RxSwift의 자리를 Combine이 대체할 것이라고 말한다.

하지만 아직까지 RxSwift가 더 많이 사용되는 이유는 바로 최소 지원 버전 때문이다.

RxSwift의 최소 지원 버전은 iOS 8.0인 반면에, Combine의 최소 지원 버전은 iOS 13.0이다.

이제 막 iOS 16버전으로 업그레이드 된 상황에서 최소 지원 버전을 12.0이하로 하는 앱들도 적지 않기 때문에,

아직까지 현업에서 Combine이 활발하게 쓰이기에는 어려움이 있다.

그렇기에 현재 iOS개발을 하고 있다면 RxSwift와 Combine 모두 알아두는 것이 유용하다.
