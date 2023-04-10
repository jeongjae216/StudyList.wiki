# 1. URLSession과 Alamofire란?

앱을 개발하다보면 서버와 통신하여 필요한 데이터를 받아와야 하는 경우가 생기는데,

이 때 서버에서 데이터를 받아오기 위해서는 URLSession과 Alamofire 중에

하나를 사용하여야 한다.

둘 중 어느 것을 사용해도 크게 상관은 없지만,

두개의 차이를 모르고 사용하는 것과 알고 사용하는 것은 다르니 짚고 넘어가보도록 하자.

### 1-1. URLSession이란?

URLSession은 iOS에서 제공하는 HTTP를 이용한 네트워킹을 통해, 

데이터를 주고받을 수 있도록 도와주는 API를 제공해주는 클래스이다.

### 1-2. Alamofire란?

Alamofire는 URLSession을 기반으로 하는 HTTP 네트워킹 라이브러리이며,

URLSession보다 더욱 직관적이고 간결하다.

# 2. URLSession과 Alamofire의 차이점

## 2-1. URLSession

- ### URLSession의 4가지 Session

1. Default Session :   
Shared Session과 유사하지만 사용자가 직접 구성할 수 있고,   
기본적인 Session으로 디스크 기반 캐싱을 지원하며,   
데이터를 점진적으로 받아올 수 있도록 delegate를 할당할 수 있다.

2. Ephemeral Session:   
Shared Session과 비슷하지만 어떠한 데이터도 저장하지 않는다.

3. Background Session:   
앱이 백그라운드에 있어도 통신을 진행한다.

4. Shared Session:   
Singleton인 기본 Session이며, 사용자가 직접 구성할 수 없기에,   
요구 사항이 매우 제한적인 경우에 사용하기 좋다.

- ### URLSession의 4가지 Task

1. Data Task:   
NSData 객체를 사용하여 데이터를 주고 받는 Task이다. 주로 짧고 빈번한 통신에 사용한다.

2. Upload Task:   
데이터를 업로드하고, 앱이 실행되지 않는 동안 백그라운드 업로드를 지원한다.

3. Download Task:   
파일 형식으로 데이터를 검색하고, 앱이 실행되지 않는 동안 백그라운드 다운로드 및 업로드를 지원한다.

4. Websocket:   
웹소켓 작업은 RFC 6455에 정의된 WebSocket 프로토콜을 사용하여 TCP, TLS를 통해 메시지를 교환한다.

## 2-2. Alamofire

- ### Alamofire 기능
   - 연결가능한 Request/Response 메서드.
   - URL/ JSON/ plist 파라미터 인코딩.
   - 파일/ 데이타/ 스트림/ 멀티파트 폼 데이터 업로드.
   - Request 또는 Resume 데이터를 활용한 다운로드.
   - NSURLCredential을 통한 인증.
   - HTTP 리스폰스 검증.
   - TLS 인증서와 공개 키 Pinning.
   - 진행 상태 클로저와 NSProgress.
   - cURL 디버깅 출력.
   - 광범위한 단위 테스트 보장.

## 2-3. URLSession과 Alamofire의 코드 비교

#### URLSession 코드 예제

```Swift
// URL Session Code
var request = URLRequest(url: URL(string: "https://api.github.com/users")!)
request.httpMethod = "POST"
let params = ["id":id, "password":password] as Dictionary

do {
   try request.httpBody = JSONSerialization.data(withJSONObject: params, options: [])
} catch {
   return
}

request.addValue("application/json", forHTTPHeaderField: "Content-Type")
request.addValue("application/json", forHTTPHeaderField: "Accept")

URLSession.shared.dataTask(with: request, completionHandler: {(data, response, error) -> Void in
   if let response = response as? HTTPURLResponse, 200...299 ~= response.statusCode {
      //SUCCESS
   } else {
      //Failure
   }
})
```

#### Alamofire 코드 예제

```Swift
AF.request(
      "https://api.github.com/users", 
      method: .get, parameters: param, 
      encoding: URLEncoding.default, 
      headers: ["Content-Type":"application/json", 
      "Accept":"application/json"]
   )
   .validate(statusCode: 200..<300)
   .responseJSON { (response) in
      if let JSON = response.result.value {
         print(JSON)
      }
   }
```

위에 URLSession과 Alamofire의 코드 예제를 보면,

확실히 Alamofire의 코드가 URLSession의 코드보다 더 간략하고 간단한 것을 확인할 수 있다.

어떻게 같은 내용의 코드인데 이렇게 차이가 나는 것일까?

그 이유는 URLSession은 request 객체를 생성하면 Method 설정, 

parameter를 딕셔너리로 만든 후 JSON으로 encoding, 

이후에 httpbody에 넣어주고 따로 header도 addValue로 넣어줘야하며,

completionHandler에서 성공 유무도 따로 검사해줘야한다.

반면에, Alamofire는 request 메소드의 파라미터로 http통신 파라미터를 넣어주면 

encoding 값으로 어떻게 파라미터를 인코딩 할지, 또 어떻게 값이 전달 될 지 정해주고,

URLEncoding.default가 get,head,delete일 경우에는 query 파라미터로 붙히게 되며,

나머지일 경우에는 http body로 값이 전달 된다.

또한 validate로 유효성 체크도 진행 할 수 있으며,

responseJSON,responseData 등 response로 받는 data의 형식도 정할 수 있다.

한마디로, URLSession의 기능들을 Wrapping하여 만든 라이브러리이기 때문에,

URLSession보다 코드가 더 간결할 수 밖에 없다.

# 3. 정리

그렇다면 무조건 URLSession보다 Alamofire가 더 좋을까? 

그건 아니라고 생각한다.

간혹 대기업 회사에서의 입사 시험 과제 중 오직 Swift만을 이용하여,

애플리케이션을 구현하는 과제를 진행했었다는 후기를 본 적이 있다.

이렇듯 Alamofire는 URLSession을 대신하는 편리한 라이브러리이지만,

URLSession에 대한 사용법도 인지하고 있을 필요성이 있다고 생각한다.

------

### 참고자료

https://velog.io/@simh3077/URLSession%EA%B3%BC-Alamofire%EB%A5%BC-%EB%B9%84%EA%B5%90%ED%95%B4%EB%B3%B4%EC%9E%90.-with-SwiftUI#-alamofire

https://velog.io/@zaezero/URL-Session%EA%B3%BC-Alamofire#%EA%B7%B8%EB%9F%BC-alamofire%EB%8A%94-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80