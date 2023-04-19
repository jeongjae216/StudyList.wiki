# 1. 고차함수란?

고차함수는 다른 함수를 전달인자로 받거나 함수실행의 결과를 함수로 반환하는 함수 를 뜻한다.

스위프트의 함수(클로저)는 일급시민이기 때문에 함수의 전달인자로 전달할 수 있으며, 함수의 결과값으로 반환할 수 있다.

# 2. 고차함수의 종류와 기능

## map 함수

map 함수는 컨테이너 내부의 기존 데이터를 변형하여 새로운 컨테이너를 생성한다.

### map 함수 예시 1

map 함수를 이용하여 기존 Int 배열의 데이터를 변형시켜 보자.

```Swift
// 기존 데이터
let numbers: [Int] = [1, 2, 3, 4, 5]
```

```Swift
// 기존 데이터에 1을 더한 수로 변환하기
let plus1Numbers: [Int] = numbers.map { (number: Int) -> Int in
    return number + 1
}

//출력 값
print(plus1Numbers) // [2, 3, 4, 5, 6]
```

```Swift
// 기존 데이터에 1을 뺀 수로 변환하기
let minus1Numbers: [Int] = numbers.map { (number: Int) -> Int in
    return number - 1
}

// 출력 값
print(minus1Numbers) // [0, 1, 2, 3, 4]
```

```Swift
// 기존 데이터에 2를 곱한 수로 변환하기
let doubleNumbers: [Int] = numbers.map { (number: Int) -> Int in
    return number * 2
}

// 출력 값
print(doubleNumbers) // [2, 4, 6, 8, 10]
```

```Swift
// 기존 데이터에 3을 곱한 수로 변환하기
let tripleNumbers: [Int] = numbers.map { (number: Int) -> Int in
    return number * 3
}

// 출력 값
print(tripleNumbers) // [3, 6, 9, 12, 15]
```

### map 함수 예시 2

map 함수를 이용하여 기존 Int 배열의 데이터를 String 배열로 변형시켜 보자.

```Swift
// 기존 숫자 데이터를 문자열로 변환하기
let stringNubers: [String] = numbers.map { (number: Int) -> String in
    return "\(number)"
}

// 출력 값
print(stringNumbers) // ["1", "2", "3", "4", "5"]

```

## filter 함수

filter 함수는 컨테이너 내부의 값을 걸러서 새로운 컨테이너로 추출한다.

### filter 함수 예시 1

filter 함수를 이용하여 기존 Int 배열의 데이터에서 특정 Int로만 배열을 재구성해보자.

```Swift
// 기존 데이터
let numbers: [Int] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

```Swift
// 기존 데이터에서 홀수만 나오게 만들기
let oddNumbers: [Int] = numbers.filter { (number: Int) -> Bool in
    return number % 2 != 0
}

// 출력 값
print(oddNumbers) // [1, 3, 5, 7, 9]
```

```Swift
// 기존 데이터에서 짝수만 나오게 만들기
let evenNumbers: [Int] = numbers.filter { (number: Int) -> Bool in
    return number % 2 == 0
}

// 출력 값
print(evenNumbers) // [2, 4, 6, 8, 10]
```

### filter 함수 예시 2

filter 함수를 이용하여 기존 String 배열의 데이터에서 특정 String으로만 배열을 재구성해보자.

```Swift
// 기존 데이터
let strings: [String] = ["피자", "탕수육", "치킨", "짜장면", "햄버거"]
```

```Swift
// 기존 데이터에서 글자수가 2개인 것만 나오게 만들기
let twoLetterFood: [String] = strings.filter { (food: String) -> Bool in
    return food.count == 2
}

// 출력 값
print(twoLetterFood) // ["피자", "치킨"]
```

```Swift
// 기존 데이터에서 글자수가 3개인 것만 나오게 만들기
let threeLetterFood: [String] = strings.filter { (food: String) -> Bool in
    return food.count == 3
}

// 출력 값
print(threeLetterFood) // ["탕수육", "짜장면", "햄버거"]
```

## reduce 함수

reduce 함수는 컨테이너 내부의 콘텐츠를 하나로 통합한다.

### reduce 함수 예시 1

reduce 함수를 이용하여 기존 Int 배열의 데이터를 하나의 Int로 통합해보자.

```Swift
// 기존 데이터
let numbers: [Int] = [1, 2, 3, 4, 5]
```

```Swift
// 기존 Int 배열의 숫자들을 전부 더해 하나의 숫자로 만들기
let sumNumber: Int = numbers.reduce(0) { (first: Int, second: Int) -> Int in
    return first + second
}

// 출력 값
print(sumNumber) // 15
```

```Swift
// 기존 Int 배열의 숫자들을 전부 빼 하나의 숫자로 만들기
let substractNumber: Int = numbers.reduce(0) { (first: Int, second: Int) -> Int in
    return first - second
}

// 출력 값
print(substractNumber) // -15
```

```Swift
// 기존 Int 배열의 숫자들을 전부 곱해 하나의 숫자로 만들기
let multiplyNumber: Int = numbers.reduce(1) { (first: Int, second: Int) -> Int in
    return first * second
}

// 출력 값
print(multiplyNumber) // 120
```

### reduce 함수 예시 2

reduce 함수를 이용하여 기존 String 배열의 데이터를 하나의 String으로 통합해보자.

```Swift
// 기존 데이터
let strings: [String] = ["S", "W", "I", "F", "T"]
```

```Swift
// 기존 String 배열의 문자열들을 전부 합쳐 하나의 단어로 만들기
let sumString: String = strings.reduce("") { (first: String, second: String) -> String in
    return first + second
}

// 출력 값
print(sumString) // "SWIFT"
```


# 3. 정리

고차함수를 사용하지 않더라도 반복문(for문, while문, switch문)을 통해 코드를 구현할 수 있지만,

고차함수를 사용하면 반복문을 사용할 때 보다 코드들을 더욱 간결하게 정리할 수 있기에,

고차함수를 사용하는 방법을 숙지하고 고차함수를 이용하여 여러가지 코드를 짜는 연습을 해보자.

------

### 참고자료

https://yagom.github.io/swift_basic/contents/22_higher_order_function/

