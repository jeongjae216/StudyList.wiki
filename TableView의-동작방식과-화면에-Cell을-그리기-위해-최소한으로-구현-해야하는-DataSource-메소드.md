# 1. TableView의 동작방식

처음 Cell이 만들어질 때 awakeFromNib가 호출된다.

awakeFromNib()로 셀을 만들어준 후 tableView(_:willDisplay:forRowAt:)이 만들어지는 셀마다 실행된다.

화면에 display되는 셀까지 만들어진 후에 tableView(_:prefetchRowsAt:indexPath:)가 호출된다.

prefetch 화면이 display되는 셀 이후의 10개의 셀들을 미리 호출하는 작업을 한다.

그 다음 테이블뷰를 스크롤했을 때의 작동에 대해 알아보자.

스크롤 하면서 보여지는 셀에 cellForRowAt, willDisplay가 발생하고, 

prefetchRowsAt이 작동하면서 prefetch queue에 있는 셀들을 조회한다.

그 후에 tableView(_:didEndDisplaying:forRowAt:)가 호출되면서 display되던 셀이 사라진다.

그 후로 작동하다보면 셀이 만들어질 때 awakeFromNib()가 아닌 prepareForReuse()가 호출되는 것을 확인할 수 있다. 

셀이 빠른 시기에 재사용된다면 dequeueReuableCell 함수가 리턴되기 전에 호출된다.

# 2. UITableViewDataSoure 메소드란?

DataSource 메소드는 UITableView 를 생성하고 수정하는데 필요한 정보를 UITableView 객체에 제공한다.

DataSource 메소드는 데이터 모델의 Delegate로, UITableView의 시각적 모양에 대한 최소한의 정보를 제공한다.

UITableView 객체에 색션 수와 행의 수를 알려주며, 행의 삽입, 삭제 및 재정렬 하는 기능을 선택적으로 구현할 수 있다.

# 3. 화면에 Cell을 그리기 위해 최소한으로 구현해야 하는 DataSource 매소드

### 1. numberOfRowsInSection

```Swift
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
   retrun (넣을 행의 갯수)
}
```

테이블 뷰의 섹션에 몇개의 행을 넣을 것인지 설정해주는 메소드이다.

반환 값이 Int이기 때문에 넣을 행의 개수를 retrun 해주면 된다.

### 2. cellForRowAt

```Swift
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
   let cell = tableView.dequeueReusableCell(withIdentifier: "셀의 Identifier", for: indexPath)

   return cell
}
```

화면에 Cell을 그리기 위한 가장 중요한 메소드이며,

Cell의 프로퍼티에 접근하여 값을 할당해줄 수 있고, 

각 셀의 정보를 반환해준다.

# 4. 정리

TableView를 배우다 보면 Delegate나 DataSource 메소들 때문에 다소 어렵게 느껴질 수 있을텐데,

생소해서 어렵다 느껴질 뿐이지 생각보다 어렵지 않으니 너무 겁먹지 말길 바란다.

------

### 참고자료

https://github.com/iOS-SOPT-iNNovation/iOS_Traning/issues/17