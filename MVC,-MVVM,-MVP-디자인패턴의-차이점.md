# 1. MVC, MVVM, MVP 디자인패턴이란?

디자인 패턴이란 개발자들끼리 의사소통과 협업을 보다 원할하게 할 수 있도록 코드들의 패턴을 만들고, 

코드의 질과 효율성을 높이기 위해 GoF라고 불리우는 4명의 개발자들이 

자신들만의 노하우와 경험을 축척, 압축하여 구체적으로 체계화시켜 정리한 것이다.

디자인 패턴에는 크게 MVC 패턴과 MVC 패턴으로부터 파생된 MVVM, MVP 패턴이 있는데,

각자의 패턴에는 어떠한 특징들이 있는지 알아보자.

### 1-1. MVC 패턴이란?

MVC 패턴은 Model, View, Controller의 약자이며,

하나의 어플리케이션, 프로젝트를 구성할 때 그 구성요소를 세가지의 역할로 구분한 패턴이다. 

### 1-2. MVVM 패턴이란?

MVVM 패턴은 Model, View, ViewModel로 이루어져있으며, 

각각의 단위 별로 의존성을 줄이고, 화면 처리에 초점을 맞춘 디자인 패턴이다.

### 1-3. MVP 패턴이란?

MVP 패턴은 Model, View, Presenter 로 이루어진 디자인 패턴이며, 

MVC 패턴에서 Controller가 하는 역할을 Presenter가 대신 해준다.

# 2. MVC, MVVM, MVP 디자인 패턴의 차이점

### 2-1. 구조 비교

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F7IE8f%2FbtqBRvw9sFF%2FAGLRdsOLuvNZ9okmGOlkx1%2Fimg.png" width="400">

MVC 패턴

- Model : 앱에서 사용되는 데이터와 그 데이터를 처리해주는 부분.
- View : 사용자에게 보여지는 UI 부분.
- Controller : 사용자의 입력(Action)을 받고 처리하는 부분.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FCiXz0%2FbtqBQ1iMiVT%2FstaXr7UO95opKgXEU01EY0%2Fimg.png" width="400">

MVVM 패턴

- Model : 앱에서 사용되는 데이터와 그 데이터를 처리하는 부분.
- View : 사용자에게 보여지는 UI 부분.
- View Model : View를 표현하기 위한 Model이며, View를 표현하기 위한 데이터를 처리하는 부분.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FclZlsT%2FbtqBTLzeUCL%2FIDA8Ga6Yarndgr88g9Nkhk%2Fimg.png" width="400">

MVP 패턴

- Model : 앱에서 사용되는 데이터와 그 데이터를 처리하는 부분.
- View : 사용자에게 보여지는 UI 부분.
- Presenter : View에서 요청한 정보를 Model로 만들어 View에 전달해 주는 부분. (View와 Model의 징검다리 역할)

### 2-2. 동작 비교

| | MVC 패턴 동작 순서 | MVVM 패턴 동작 순서 | MVP 패턴 동작 순서 |
| ------ | ------ | ------ | ------ |
| 1 | 사용자의 Action이 Controller를 통해 들어옴. | 사용자의 Action이 View를 통해 들어옴. | 사용자의 Action이 View를 통해 들어옴. |
| 2 | Controller에서 사용자의 Action을 확인하고, Model을 업데이트. | View에 Action이 들어오면, Command 패턴으로 View Model에 Action을 전달. | View에서 Presenter에게 데이터를 요청. |
| 3 | Controller에서 Model을 보여줄 View를 선택. | View Model에서 Model에게 데이터를 요청. | Presenter에서 요청 받은 데이터를 Model에게 재요청. |
| 4 | View에서 Model을 이용하여 사용자에게 화면을 전송. | Model에서 View Model에게 요청 받은 데이터를 응답. | Model에서 Presneter에게 요청 받은 데이터를 응답. |
| 5 | - | View Model에서 Model로부터 응답 받은 데이터를 가공하여 저장. | Presenter에서 Model에게 응답 받은 데이터를 View에게 응답. |
| 6 | - | View와 View Model을 통해 Data Binding을 하여 사용자에게 화면을 전송. | View에서 Presenter가 응답한 데이터를 이용하여 사용자에게 화면을 전송. |

### 2-3. 특징 비교

| MVC 패턴 특징 | MVVM 패턴 동작 특징 | MVP 패턴 동작 특징 |
| ------ | ------ | ------ |
| Controller는 여러개의 View를 선택할 수 있는 1:n 구조이며, View를 선택할 뿐 직접 업데이트를 하지는 않는다. | MVVM 패턴은 Command 패턴과 DataBinding 두 가지 패턴을 사용하여 구현되어 있고, 두 가지 패턴을 이용하여 View와 View Model 사이의 의존성을 없앤 것이 특징이며, View Model과 View는 1:n 구조다. | Presenter는 View와 Model의 인스턴스를 가지고 있어 둘을 이어주는 역할을 하며, Presenter와 View는 1:1 구조다. |

### 2-4. 장점 비교

| MVC 패턴 장점 | MVVM 패턴 장점 | MVP 패턴 장점 |
| ------ | ------ | ------ |
| 보편적으로 널리 사용되고 있는 패턴이며 패턴 중 가장 단순하다. | View와 Model, View와 View Model 사이의 의존성을 없애서 각각의 부분을 독립적으로 만들었기 때문에, 모듈화 하여 개발할 수 있다. | View와 Model의 의존성이 없으며, MVC 패턴의 단점이었던 View와 Model의 의존성을 해결하였다. |

### 2-5. 단점 비교

| MVC 패턴 단점 | MVVM 패턴 단점 | MVP 패턴 단점 |
| ------ | ------ | ------ |
| View와 Model 사이에 의존성이 높기 때문에, 앱이 커질수록 복잡하고 유지보수다 어렵다. | View Model의 설계가 쉽지 않다. | View와 Presenter 사이의 의존성이 높으며, 앱이 복잡해질수록 View와 Presenter 사이의 의존성이 강해진다. |

# 3. 정리

그렇다면 이 세가지 패턴을 상황에 맞게 잘 사용하여야 하는데,

각 패턴이 사용되기에 적합한 상황은 무엇일까?

위에 각 패턴의 장점과 단점에도 설명했듯이,

**MVC패턴**은 개발을 함에 있어서 한 파일에 많은 양의 코드들이 있기 때문에,

유지보수 측면에서 코드들을 수정하기에 불편하고 어려움이 있지만,

패턴이 단순하기 때문에 개발속도면에 있어서 빠르고 간편하기 때문에 사용한다.

**MVVM패턴**은 관리해야하는 파일이 많기 때문에 개발 측면에서 속도도 떨어지고,

오래 걸린다는 단점이 있지만,

코드를 수정해야 하는 상황에서 파일이 세분화 되어있기 떄문에, 

부분적으로 코드 수정하기가 용이하기에 사용된다.

**MVP패턴**은 앱이 복잡해질수록 View와 Presenter 사이의 의존성이 강해진다는 단점이 있지만,

MVC패턴에서의 View와 Controller사이에 강한 의존성을 끊어내어 MVC패턴의 단점을 보완하고자 사용한다.

------

### 참고자료

https://beomy.tistory.com/43
