# 1. Objective-C와 Swift란 무엇인가?

영어 공부를 하기 위해서는 알파벳을 알아야하고, 수학 공부를 하기 위해서는 숫자를 알아야하듯이,

iOS개발을 하기 위해서는 반드시 Objective-C나 Swift라는 언어 둘 중 하나를 숙지해야합니다.

그렇다면 과연 어떤 언어를 배우는게 앞으로의 전망에 있어서 더 좋을까요?

### 1-1. Objective-C란?

Objective-C는 1980년대에 만들어진 C언에서 파생된 객체 지향형 언어이며,

Swift 등장 이전까지 애플의 표준 프로그래밍 언어로 자리잡고 있던 언어입니다.

### 1-2. Swift란?

Swift는 기존의 애플의 언어인 Objective-C보다

더 배우기 쉽고, 사용하기 쉬운 언어를 만들고자

2014년도에 만들어진 애플의 새로운 (객체 지향형, 함수형) 프로그래밍 언어입니다.

# 2. Objective-C와 Swift의 차이점

Swift가 등장하기 이전에 애플의 프로그래밍 운영체제는 

Objective-C의 단독체제였는데요.

그렇다면 왜 기존의 Objective-C를 두고 Swift를 사용하는걸까요?

그 이유는 Objective-C와는 차별화 된 Swift만의 여러가지 특징들 덕분인데요.

두 언어 사이에는 어떠한 차이가 있는지 한번 알아보도록 하겠습니다.

### 2-1. Objective-C와 Swift의 특징 비교

| Objective-C의 특징 | Swift의 특징 |
| ------ | ------ |
| 객체 지향형 언어 | 객체 지향형, 함수형 언어 |
| C언어를 기반으로 파생된 언어 | C언어와 Objective-C보다 더욱 간결해진 문법 |
| 동적 바인딩, 런타임 레시버 시스템, 다중 상속 등의 특징을 가짐 | 자동으로 메모리를 관리해주는 [ARC](https://jusung.gitbook.io/the-swift-language-guide/language-guide/23-automatic-reference-counting) 지원 |
| C언어와의 호환성이 뛰어나 C언어로 작성된 코드와 연동이 쉬움 | 애플에서 직접 개발한 언어로, iOS앱 개발에 최적화된 언어 |

### 2-2. Objective-C와 Swift의 장단점 비교

| Objective-C의 장점 | Swift의 장점 |
| ------ | ------ |
| 오래된 언어이므로, 축적된 라이브러리나 개발자들의 경험을 활용 가능 | [ARC](https://jusung.gitbook.io/the-swift-language-guide/language-guide/23-automatic-reference-counting)를 이용한 메모리 관리로 개발자의 부담을 줄여줌 |
| C언어와의 호환성이 뛰어나, 기존의 C언어로 작성된 코드와 연동이 용이함 | Objective-C에 비해 문법이 간결하고 가독성이 좋음 |
| 런타임 레시버 시스템을 이용하여 다이나믹한 프로그래밍이 가능 | 함수형 프로그래밍을 지원하며, 클로저, 제네릭 등의 기능을 제공함 |

| Objective-C의 단점 | Swift의 단점 |
| ------ | ------ |
| Swift의 비해 문법이 복잡하고 가독성이 떨어짐 | Objective-C에 비해 축적된 라이브러리와 경험이 부족함 |
| 메모리 관리를 수동적으로 해줘야 함 | Objective-C에 비해 앱의 크기가 큼 |
| Swift의 비해 개발 속도가 떨어짐 | 숙련도에 따라 Objective-C보다 퍼포먼스가 떨어질 수 있음 |

### 2-3. Objective-C와 Swift의 문법 비교

| Objective-C의 문법 | Swift의 문법 |
| ------ | ------ |
| 비교적 복잡한 문법 | 비교적 간결한 문법 |
| 타입을 항상 확실하게 선언해줘야 함 | type inference 기능을 지원하여, 타입을 선언하지 않아도 자동으로 타입을 추론 가능 |

### 2-4. Objective-C와 Swift의 생산성 비교

| Objective-C의 생산성 | Swift의 생산성 |
| ------ | ------ |
| Swift보다 비교적 많은 양의 코드를 작성해야 하는 경우가 많으므로 개발 속도가 상대적으로 떨어짐 | Playground 기능을 통해 빠른 코드 테스트 및 프로토타이핑이 가능하며, 함수형 프로그래밍을 통해 코드 작성 시 생산성을 높일 수 있음 |

# 3. 정리

Objective-C는 iOS 앱 개발의 초기 때부터 사용되어 온 언어로써, 

축적되어 있는 많은 양의 라이브러리와 개발자들의 경험을 활용할 수 있다는 장점이 있습니다.

하지만 메모리적인 측면에서 메모리 관리가 수동적으로 이루어져야 하며,

문법이 복잡하고 가독성이 떨어진다는 단점이 있습니다.

그에 반해 Swift는 [ARC](https://jusung.gitbook.io/the-swift-language-guide/language-guide/23-automatic-reference-counting)를 통하여 자동적으로 메모리를 관리해주며,

Objective-C에 비해 비교적 문법이 간결하고 가독성이 좋습니다.

따라서 Objective-C와 Swift 두 언어를 비교하였을 때,

Swift가 문법, 성능, 생산성 면에서 Objective-C보다 우수하므로,

대부분의 최근 앱들은 Swift를 사용하여 개발을 하는 추세이며,

기존의 Objective-C로 개발된 앱들도 점진적으로 Swift로 전환해가는 추세입니다.

------

### 참고자료

https://blacktrees.tistory.com/entry/iOS-Objective-C-Swift%EB%9E%80
