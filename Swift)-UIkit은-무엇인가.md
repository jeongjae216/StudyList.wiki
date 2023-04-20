<img src="https://developer.apple.com/assets/elements/icons/swiftui/swiftui-96x96_2x.png" width="200">

# 1. UIkit이란?

UIKit은 iOS 애플리케이션의 사용자 인터페이스를 구현하고 이벤트를 관리하는 프레임워크이며,

iOS와 tbOS플랫폼에서 사용한다.

UIKit 프레임워크는 제스처 처리, 애니메이션, 그림 그리기, 이미지 처리, 텍스트 처리 등 

사용자의 이벤트 처리를 위한 클래스를 포함한다.

또한 테이블뷰, 슬라이더, 버튼, 텍스트 필드, 얼럿 창 등 애플리케이션 화면을 구성하는 요소들을 포함한다.

UIKit 클래스 중 UIResponder에서 파생된 클래스나 사용자 인터페이스에 관련된 클래스는 

애플리케이션의 메인 스레드(혹은 메인 디스패치 큐)에서만 사용한다.

# 2. UIKit 기능 별 요소

### 2-1. 사용자 인터페이스

• view and Control : 화면에 콘텐츠 표시

• view Controller : 사용자 인터페이스 관리

• Animation and Haptics : 애니메이션과 햅틱을 통한 피드백 제공

• Window and Screen : 뷰 계층을 위한 윈도우 제공

### 2-2. 사용자 액션

• Touch, Press, Gesture : 제스처 인식기를 통한 이벤트 처리 로직

• Drag and Drop : 화면 위에서 드래그 앤 드롭 기능

• Peek and Pop : 3D터치에 대응한 미리보기 기능

• keyboard and Menu : 키보드 입력을 처리 및 사용자 정의 메뉴 표시

# 3. 정리

UIKit은 iOS 개발을 함에 있어서 가장 많이 마주치는 프레임워크 중 하나이다.

자세하게 알지 못하더라도 숨 쉬듯 당연하게 사용하는 수준이지만,

자세히 알아두어서 나쁠건 없으니 자세히 알아두도록 하자.

