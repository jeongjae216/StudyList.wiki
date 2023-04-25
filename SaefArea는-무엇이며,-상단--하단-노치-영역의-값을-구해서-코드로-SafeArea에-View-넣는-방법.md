# 1. SafeArea란?

<img src="https://blog.kakaocdn.net/dn/AImOg/btrbEM5GMCg/DCF7RSR4tORKaoZJt87aak/img.png" width="500">

아이폰 X 부터 나온 개념으로, 상단이 노치로 되어있는 아이폰이 등장하면서 

상단의 노치와 하단의 홈바에는 콘텐츠가 제대로 표시되지 않기 때문에, 

이 부분을 제외하고 콘텐츠가 안전하게 표시될 수 있는 영역을 의미한다.

# 2. 코드로 SafeArea에 뷰 넣는 방법

<img src="https://ifh.cc/g/bMVJFD.png" width="200" height="400">

```Swift
import UIKit

class ViewController: UIViewController {
    
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        //최상위 뷰의 배경색을 파란색으로 설정
        self.view.backgroundColor = .blue


}
```

SafeArea에 View를 만들어 넣기 전에 최상위 뷰의 색상을 파란색으로 설정하여 비교할 때의 가시성을 높여준다.

위에서 보이는 것처럼 최상위 뷰의 SafeArea는 항상 무시되어 있는 상태이다.

```Swift
//최상위 뷰의 Window를 변수에 할당
let scenes = UIApplication.shared.connectedScenes
let windowScene = scenes.first as? UIWindowScene
let window = windowScene?.windows.first
```

최상위 뷰의 Window를 변수에 할당하여, 최상위 뷰의 Window에 접근할 수 있도록 해준다.

```Swift
//최상위 뷰의 Window의 SafeArea 상단과 하단을 변수에 할당
let topPadding = CGFloat(window?.safeAreaInsets.top ?? 0)
let bottomPadding = CGFloat(window?.safeAreaInsets.bottom ?? 0)
```

SafeArea의 높이를 구하기 위해 SafeArea의 상단과 하단 값을 변수에 할당한다.

여기서 SafeArea의 높이 값은 기종에 따라 달라질 수 있기 때문에, Window에 접근하여 불러온다.

```Swift
//subView를 생성하고, subView의 위치를 잡아준다.
let rect = CGRect(x: 0, y: topPadding, width: self.view.frame.size.width, height: self.view.frame.size.height - topPadding - bottomPadding)
let subView = UIView(frame: rect)
```

subView를 최상위 뷰 위에 위치하도록 x, y 좌표계를 설정해준다.

x 좌표를 0, y 좌표를 SafeArea의 상단 값으로 주어 subView의 상단을 최상위 뷰 SafeArea 상단과 일치하도록 해준다.

좌, 우에는 SafeArea가 없기 때문에 subView의 width 값과 최상위 뷰의 width 값을 같게 해준다.

subView의 상단이 최상위 뷰의 상단과 일치하기 때문에, 

최상위 뷰의 높이에서 SafeArea 상단과 하단을 빼준 값을 subView의 높이에 할당해준다.

```Swift
//subView의 배경색을 노란색으로 설정
subView.backgroundColor = .yellow
```

파란색 배경의 최상위 뷰와 비교가 잘 되도록 subView의 배경색을 노란색으로 설정해준다.

```Swift
//최상위 뷰의 만들어놓은 subView를 추가해준다.
self.view.addSubview(subView)
```

위에 코드처럼 만들어 놓은 subView를 최상위 뷰의 추가해주면 아래 사진과 같이 정상적으로 SafeArea에 subView가 추가된 것을 볼 수 있다.

<img src="https://ifh.cc/g/YcTajb.png" width="200" height="400">

```Swift
//전체 코드
import UIKit

class ViewController: UIViewController {
    
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        //최상위 뷰의 배경색을 파란색으로 설정
        self.view.backgroundColor = .blue
        
        
        //최상위 뷰의 Window를 변수에 할당
        let scenes = UIApplication.shared.connectedScenes
        let windowScene = scenes.first as? UIWindowScene
        let window = windowScene?.windows.first
        
        //최상위 뷰의 Window의 SafeArea 상단과 하단을 변수에 할당
        let topPadding = CGFloat(window?.safeAreaInsets.top ?? 0)
        let bottomPadding = CGFloat(window?.safeAreaInsets.bottom ?? 0)
        
        //subView를 생성하고, subView의 위치를 잡아준다.
        let rect = CGRect(x: 0, y: topPadding, width: self.view.frame.size.width, height: self.view.frame.size.height - topPadding - bottomPadding)
        let subView = UIView(frame: rect)
        
        //subView의 배경색을 노란색으로 설정
        subView.backgroundColor = .yellow
        
        //최상위 뷰의 만들어놓은 subView를 추가해준다.
        self.view.addSubview(subView)
    }
    

}
```

# 3. 정리

StoryBoard로 UI를 만들면 복잡한 코드 없이도 각 기종의 SafeArea에 알맞게 View를 넣을 수 있다.

하지만 간혹 코드만으로 UI를 구성해야 하는 경우도 있기 때문에,

코드로 SafeArea에 View를 넣는 방법도 알아두는 것이 좋다.