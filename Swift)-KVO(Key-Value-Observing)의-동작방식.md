# 1. KVO란?

Key-Value Observing의 약자이며, 객체의 프로퍼티의 변경사항을 

다른 객체에 알리기 위해 사용하는 코코아 프로그래밍 패턴이다. 

Model과 View와 같이 논리적으로 분리된 파트 간의 변경사항을 전달하는데 유용하며,

NSObjec를 상속한 클래스에서만 KVO를 사용할 수 있다.

# 2. KVO의 동작방식

KVO는 NSObject에서 상속받은 클래스에서만 키 값을 관찰할 수 있기 때문에, 

Swift에서 사용하려면 @objc 어노테이션을 붙여서 사용해야한다.

애플 공식문서에서 제공하는 예제 코드를 통해 어떻게 동작하는지 알아보자.

```Swift
class MyObjectToObserve: NSObject {


    @objc dynamic var myDate = NSDate(timeIntervalSince1970: 0) // 1970
    func updateDate() {
        myDate = myDate.addingTimeInterval(Double(2 << 30)) // Adds about 68 years.
    }


}
```

Swift 런타임과 Objective-C 런타임은 다르게 동작하게 되는데 dynamic 키워드를 통해, 

Objective-C 런타임을 사용한 동적 디스패치를 가능하게 하고, objc 속성이 암시적으로 표시되게 한다.

NSDate()는 Swift에서 제공하는 Date()와 동일한 기능을 하는 객체로 보면 되는데,

이 둘의 차이점은 NSDate는 NSObject를 상속받은 클래스이고, Date는 구조체로 작성되어 있다는 것이다.

NSDate(timeIntervalSince1970: TimeInterval) -> 파라미터에 초(sec)를 넣으면,

1970년 1월 1일 00:00:00 UTC 기준으로 시간을 계산해서 반환해준다. 

```Swift
var testMyDate = NSDate(timeIntervalSince1970: 60)
print(testMyDate) // 1970-01-01 00:01:00 +0000
```

60초를 넣으면 이런 식으로 계산된다.

updateDate()에 쓰인 addingTimeInterval(TimeInterval)은 

기존에 계산된 값에 추가적으로 초 단위를 더해서 계산해 주는 함수이다.

```Swift
var testMyDate = NSDate(timeIntervalSince1970: 60)
print(testMyDate) // 1970-01-01 00:01:00 +0000
 
print(testMyDate.addingTimeInterval(62)) // 1970-01-01 00:02:02 +0000
```

60초였던 testMyDate에다가 62초를 추가해서 2분 2초를 반환한다.

```Swift
class MyObjectToObserve: NSObject {


    @objc dynamic var myDate = NSDate(timeIntervalSince1970: 60)
    func updateDate() {
        myDate = myDate.addingTimeInterval(62)
    }


}
```

NSObject 클래스를 상속한 MyObjectToObserve 클래스의 @object, dynamic 키워드를 붙인 

myDate를 KVO 방식으로 값의 변화를 감시할 수 있다는 걸 알 수 있다.

```Swift
class MyObserver: NSObject {


    @objc var objectToObserve: MyObjectToObserve
    var observation: NSKeyValueObservation?
 
    init(object: MyObjectToObserve) {
        objectToObserve = object
        super.init()
 
        observation = observe( \.objectToObserve.myDate, options: [.old, .new] ) { object, change in
            print("변경 전 값: \(change.oldValue!), 변경 후 값: \(change.newValue!)")
        }
    }


}
```

이제 실제로 값을 감시할 MyObserver 클래스를 만들고 observe(_ keyPath:options:changeHandler:)를 통해서 감시할 수 있다. 

myDate의 키 경로를 통해 myDate를 감시하고 있다가 

값의 변경이 일어나면 변경 전의 값과 변경 후의 값을 출력해 주는 코드를 작성했다.

(objectToObserve.myDate는 MyObjectToObserve의 myDate 키 경로를 나타낸다.)

또한 값의 변화를 알지 않아도 되면 options:를 생략해도 된다.

그럼 .oldValue와 .newValue의 값은 nil이 된다.

```Swift
let myObject = MyObjectToObserve()
let myObserver = MyObserver(object: myObject)
 
myObject.updateDate()
// 콘솔 print
// 변경 전 값: 1970-01-01 00:01:00 +0000, 변경 후 값: 1970-01-01 00:02:02 +0000
```

감시하는 myObserver에 감시당할 myObject를 전달하여 둘을 연결해 주고,

감시당하는 myObject의 myDate 속성의 값이 변경될 수 있도록 updateDate()를 실행하면 

감시당한 결과값이 아주 잘 출력되는 것을 볼 수 있다.

# 3. KVO의 장.단점

## 3-1. 장점

• 두 객체간의 동기화 달성가능하다.

• 객체의 구현을 변경하지 않고 내부 객체의 상태 변화에 대응할 수 있다.(SDK객체의 경우)

• 관찰된 프로퍼티의 이전 값(oldValue)과 최신 값(newValue)을 제공한다.

• 시스템이 알아서 removeObserver해주기 때문에, 따로 옵저버를 해제해주지 않아도 된다. 

## 3-2. 단점

• NSOject 상속해야되기 때문에, Objective-C 런타임에 의존하게 된다.

# 4. 정리

이전의 KVO 방식은 Objective-C에서 사용하던 방법을 

Swift에서 억지로 사용한 느낌이 없지 않아 있었고, 가독성 또한 굉장히 떨어졌었다. 

하지만 observe(_:options:changeHandler)의 등장으로 

보다 편리하게 값의 변화를 관찰할 수 있게 되었고 사용하기 굉장히 편리해졌다.

사실 Swift에는 willSet, didSet도 존재하지만 이 둘은 정의부 안에서의 관찰이라면, 

KVO는 정의부 바깥에서의 관찰 행위를 해주는 방법이기에 좀 더 느슨한 구조를 설계할 수 있다.

------

### 참고자료

https://zeddios.tistory.com/1220

https://im-babycoder.tistory.com/63