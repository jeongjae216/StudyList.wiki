# StoryBoard 없이 코드로 UI 구성하는 방법

Storyboard 없이 코드로 UI 구성하는 방법을 차근차근 알아보도록 합시다.

# 1. Main Interface 삭제

우선 Xcode를 열어 프로젝트를 생성해줍니다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbAsNJ4%2FbtrdqMaafK2%2F2YYei0dyX2Q4ek1cFMINE1%2Fimg.png" width="1000">

프로젝트가 생성되면 위의 사진처럼 왼쪽에 보이는 Main.storyboard 파일을 삭제해줍니다.

# 2. Info.plist 정보 수정

<img src="https://ifh.cc/g/txK5J7.jpg" width="1000">

왼쪽에 Info.plist 파일을 클릭하여,

Application Scene Manifest > Scene Configuration > Application Session Role > Item 0에 있는 

"Storyboard Name"을 선택 후 delete키를 눌러 삭제해줍니다. 

<img src="https://ifh.cc/g/kDmd6b.jpg" width="1000">

그리고 나서, 왼쪽에 프로젝트 파일을 선택하여 Build Setting 설정으로 들어간 후에,

위의 사진처럼 Filter에 "UIKit Main Storyboard File Base Name"를 검색한 후,

"UIKit Main Storyboard File Base Name"를 선택하여 delete키를 눌러 내용을 지워줍니다.

# 3. SceneDelegate의 window를 ViewController와 연결

왼쪽에 SceneDelegate 파일에 들어가서 scene 메소드를 수정해줍니다.

<img src="https://ifh.cc/g/ySra4K.jpg" width="1000">

#### < 수정 전 코드 >

```Swift
guard let windowScene = (scene as? UIWindowScene) else { return }
        
self.window = UIWindow(windowScene: windowScene)
self.window?.rootViewController = ViewController()
self.window?.makeKeyAndVisible()
```
#### < 추가되는 코드 >

<img src="https://ifh.cc/g/GsMBfQ.jpg" width="1000">

#### < 수정 후 코드 >

------

위에 과정을 모두 마무리하고 난 후에,

빌드를 하면 Storyboard 없이 정상적으로 빌드가 되는 것을 확인하실 수 있을겁니다.
