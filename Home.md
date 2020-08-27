# 함수형 프로그래밍

**함수형 프로그래밍** : 자료 처리를 <U>수학적 함수의 계산</U>으로 취급하고 <U>상태</U>와 <U>가변 데이터</U>를 멀리하는 프로그래밍 패러다임의 하나이다. (Wiki)  
> ‘함수’를 1. 변수에 2. 파라미터에 3. 반환값에 사용할 수 있으며, 4. 순수 함수 특성을 갖는다.

### ‘함수’는 일급함수(first-class function) 이다.
 - ‘함수’를 변수에 대입할 수 있다.
 - ‘함수’를 파라미터로 넘길 수 있다.
 - ‘함수’를 반환할 수 있다

### ‘함수’는 순수 함수 특성을 갖습니다.
- 참조 투명성 (No Side-Effects): 외부 상태나 변수, 환경의 영향을 받지 않고, 같은 파라미터로 함수를 호출하면 매 항상 같은 결과를 반환한다.


## 순수함수  
[위키](https://ko.wikipedia.org/wiki/%ED%95%A8%EC%88%98%ED%98%95_%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D)  
순수 함수란 함수형 프로그래밍에 필요한 개념으로 아래 조건을 만족하는 함수를 뜻한다.
- 동일한 입력에는 항상 같은 값을 반환해야 한다.
- 함수의 실행은 프로그램의 실행에 영향을 미치지 않아야 한다. (Side effect 가 없어야 한다)
- 예를 들어, 함수 내부에서 인자의 값을 변경하거나 프로그램 상태를 변경하는 것
- 순수 함수를 호출하면 프로그램의 어떠한 변화도 없고, 입력 값에 대한 결과를 예상할수 있어서 테스트하기가 쉽다.

## Immutable
함수형 프로그래밍에서는 데이터가 변할 수 없는데, 이를 불변성 데이터라고 한다.
- 데이터 변경이 필요한 경우, 원본 데이터 구조를 변경하지 않고 그 데이터를 복사본을 만들어 그 일부를 변경하고, 변경한 복사본을 사용해 작업을 진행한다.

## 일급함수/일급객체  
[위키](https://ko.wikipedia.org/wiki/%EC%9D%BC%EA%B8%89_%EA%B0%9D%EC%B2%B4)  
- 변수나 데이터 구조안에 담을 수 있다.
- 파라미터로 전달 할 수 있다.
- 반환값(return value)으로 사용할 수 있다.
- 할당에 사용된 이름과 관계없이 고유한 구별이 가능하다.
- 동적으로 프로퍼티 할당이 가능하다.

## 합성함수
[위키](https://ko.wikipedia.org/wiki/%ED%95%A8%EC%88%98%EC%9D%98_%ED%95%A9%EC%84%B1)  
- 함수에 함수를 파라미터로 전달할 수 있다.
- 함수의 반환값으로 함수를 사용할 수 있다.
- 고차 함수는 1급 함수의 부분 집합(Subset)이다.

## 커링
[위키](https://ko.wikipedia.org/wiki/%EC%BB%A4%EB%A7%81)  
‘함수’가 ‘함수’를 반환하는 것을 의미
- 여러 파라미터를 한번 에 받지않고 부분적으로 받은 후 함수의 실행을 늦출수 있다.
- 변하지 않는 부분은 별도로 정의함으로 써 간단하게 재사용 할 수 있다.

## 펑터 
[위키](https://ko.wikipedia.org/wiki/%ED%95%A8%EC%9E%90_(%EC%88%98%ED%95%99))  
박싱된 값에서 값을 뺀 후, 값에 특정 함수를 적용해 타입 과 값을 변경하고, 다시 값을 박싱하는 것


## 모나드
[이거1](https://teamdable.github.io/techblog/Moand-and-Functional-Architecture)  
[이거2](http://adit.io/posts/2013-04-17-functors,_applicatives,_and_monads_in_pictures.html)  
[이거2 한글](https://pnurep.github.io/functional%20programming/functors-applicatives-monads/#)  


> 당신이 만약 모나드를 이해하고 나면, 그걸 다른 사람에게 설명할 수 있는 능력을 잃어버리게 된다. 이것이 모나드의 저주다.  
— Douglas Crokford

> 참고 : 
(도서) 코틀린을 다루는 기술  
https://jeong-pro.tistory.com/23  
https://jeong-pro.tistory.com/24  
https://teamdable.github.io/techblog/Moand-and-Functional-Architecture  
https://overcurried.com/3%EB%B6%84%20%EB%AA%A8%EB%82%98%EB%93%9C/  
https://velog.io/@kyusung/%ED%95%A8%EC%88%98%ED%98%95-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EC%9A%94%EC%95%BD  
https://pnurep.github.io/categories/#  
https://aaronryu.github.io/2019/03/24/only-one-page-for-functional-programming/