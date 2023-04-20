# 1. AppDelegate와 SeneDelegate란?

### 1-1. AppDelegate란?

iOS 13 이전에는 AppDelegate가 app의 launch, foregrounding, backgrounding 등 

App Life-Cycle을 관리하는 역할을 하고 있었다.

하지만 iOS 13 이후로 넘어가면서 application의 entry point 역할과 

application level의 life-cycle을 관리하는 역할을 한다.

### 1-2. SeceneDelegate란?

iOS 13 이후에 AppDelegate의 일부 역할을 분담하기 위해 생겼으며,

화면에 무엇(scene/window)을 보여줄지 관리하는 역할을 한다.

# 2. AppDelegate와 SceneDelegate의 메소드

## 2-1. AppDelegate 메소드

### • func application(_: didFinishLaunchingWithOptions: ) -> Bool

application의 setup을 이 메소드 안에서 진행하게 된다. 

iOS 12 이하 버전은 multiple window를 지원하지 않았어서 

UIWindow 객체에 대한 configuration도 진행했었지만, 

이제는 multiple window를 지원하기 때문에 여러개의 window 객체를 관리한다.

### • func application(_: configurationForConnecting:options: ) -> UISceneConfiguration

application이 새로운 scene/window를 제공하려고 할 때 불리는 메소드다.

### • func application(_: didDiscardSceneSessions: )

사용자가 scene을 버릴 때 불린다. 

버리는 상황이란 swipe로 multitasking windwo를 없앤다던지, 코드로서 없애는 경우를 말한다.

## 2-2. SceneDelegate 메소드

### • scene(_: willConnectTo: options: )

UISceneSession lifecycle에서 제일 처음 불리는 메소드이며, 

첫 content view, 새로운 UIWindow를 생성하고 window의 rootViewController를 설정한다. 

이 때 헷갈리지 말아야 할 것은 'window'가 사용자가 보는 window가 아니라, 

app이 작동하는 viewport를 나타내는 것이다. 

첫 view를 만드는데 쓰이기도 하지만 이전에 disconnected 된 UI를 되돌릴 때도 사용한다.

### • sceneWillEnterForeground(_ :)

위 과정이 끝나면 불리는 메소드로, 

아래와 같은 2가지 경우에 scene이 foreground로 전환될 때 불린다.  

1) background → foreground 가 되었을 때 

2) 처음 active 상태가 되었을 때
 
### • sceneDidBecomeActive(_ :)

위 과정 다음으로 불리는 메소드로 scene이 setup 되고 화면에 보여지면서 사용 될 준비가 완료 된 상태이다. 

inactive → active로 전환 될 때도 불린다. 

그래서 inactive상태가 되면서 멈춘 task를 재실행 할 수도 있고, 

만약 처음 불렸다면 사용 준비가 완료된 것이다.

### • sceneWillResignActive(_ :)

active 상태에서 inactive 상태로 빠질 때 불리는데,

사용 중 전화가 걸려오는 등의 상황에 임시 interruption 때문에 발생할 수도 있다.

### • sceneDidEnterBackground(_ :)

scene이 foreground에서 background로 전환 될 때 불리게 되는 메소드로, 

다음에 다시 foreground에 돌아 올 때 복원할 수 있도록 state 정보를 저장하거나, 

데이터를 저장, 공유 자원을 돌려주는 등의 일을 하도록 하면 된다.

### • sceneDidDisconnect(_ :)

scene이 background로 들어갔을 때 시스템이 자원을 확보하기 위해 disconnect하려고 할 수도 있다. 

이 메소드 내에서 해야 할 가장 중요한 작업은 필요 없는 자원은 돌려주는 것이다. 

가령 디스크나 네트워크를 통해 쉽게 불러올 수 있거나 생성이 쉬운 데이터들은 돌려주고, 

사용자의 input과 같이 재생성이 어려운 데이터는 갖고 있게끔 작업을 해주어야 한다.

# 3. AppDelegate와 SceneDelegate의 차이

앞서 말했듯이, SceneDelegate는 기존 AppDelegate의 역할을 분담하기 위해 생겼기 때문에,

AppDelegate에서 처리하는 일과, SceneDelegate에서 처리하는 일에는 차이가 있다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbQhfSq%2FbtqSDu2dShk%2FOGnm3P2WLTwxcfGWkFDt1k%2Fimg.png" width="700" height="400">
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fd91AAn%2FbtqSASPRsSj%2FPYR45i1y3sVZ4rlyBOKwI1%2Fimg.png" width="700" height="400">

위에 첫번 째 사진은 ios 13 이전의 모습이고, 두번 째 사진은 iOS 13 이후에 모습이다.

사진에서 보이는 것처럼 iOS 13 이전에는 AppDelegate가 모든 역할을 혼자 담당하는 모습이지만,

iOS13 이후에는 SceneDelegate가 생겨나면서 역할이 분담되어 있는 것을 확인할 수 있다.

궁극적으로 현재 AppDelegate의 역할은 Process의 LifeCycle을 담당하고,

SceneDelegate는 UI LifeCycle을 담당한다는 차이가 있다.

# 4. 정리

개발을 하면서 AppDelegate와 SceneDelegate는 모두 중요한 역할을 한다.

각 메소드마다의 특징과 역할을 잘 숙지하여, 상황에 맞게 메소드를 잘 사용하길 바란다.

------

### 참고자료

https://sueaty.tistory.com/134
