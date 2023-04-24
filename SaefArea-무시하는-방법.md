# 1. SafeArea란?

<img src="https://blog.kakaocdn.net/dn/AImOg/btrbEM5GMCg/DCF7RSR4tORKaoZJt87aak/img.png" width="500">

아이폰 X 부터 나온 개념으로, 상단이 노치로 되어있는 아이폰이 등장하면서 

상단의 노치와 하단의 홈바에는 콘텐츠가 제대로 표시되지 않기 때문에, 

이 부분을 제외하고 콘텐츠가 안전하게 표시될 수 있는 영역을 의미한다.

# 2. SafeArea 무시하는 방법 

UIKit의 대부분은 컨텐츠 삽입 시에 자동으로 SafeArea 내부에 표시되지 않는다. 

하지만 UISCrollView와 그 하위 UITableView 및 UICollectionView는 예외이다.

기본적으로 스크롤 가능한 컨텐츠는 SafeArea와 일치하도록 컨텐츠 삽입을 하여 SafeArea 내에 콘텐츠를 표시한다.

SafeArea를 무시하고 컨텐츠를 화면에 꽉차게 표시하려면 어떻게 해야할까?

바로 "contentInsetAdjustmentBehavior" 이 속성을 바꾸어주면된다.

이 속성은 기본적으로 "automatic"으로 설정되어 있으며, 컨텐츠를 자동으로 SafeArea에 삽입하도록 도와준다.

하지만 SafeArea를 무시하고 싶다면 아래와 같이 속성을 "never"로 바꾸어주면 된다.

```Swift
override func viewDidLoad() {
    super.viewDidLoad()
    
    tableView.contentInsetAdjustmentBehavior = .never
}
```

# 3. 정리

SafeArea는 상황에 따라 필요없는 경우도 생기지만,

사진이나 동영상 같은 화면을 꽉 채워야하는 상황이 아닌 경우에는 

애플의 권고사항대로 SafeArea 사용을 준수하도록 합시다.

------

### 참고자료

https://velog.io/@ryan-son/Safe-area-%EC%A0%95%EB%A6%AC