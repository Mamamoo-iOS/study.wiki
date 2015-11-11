* **main.m**
    * main 함수를 담음, 최초 시작은 start함수가 숨어 있어서 main을 부르므로 사실 상 코딩할 수 있는 첫번째 함수
    * UIApplicationMain을 불러서 루프를 돌면서 이벤트 생기면 콜백
    * 앱이 실행되면 AppDelegate.m을 부름

* Boolean(MacType.c), bool(stdbool.h), BOOL(objc.h) 타입 확인
    * 빨간색 글씨: 우클릭 Jump to Definition
    *  보라색 글씨: command + mouse 해서 link 띄움
    * 아이폰  64bit: bool = BOOL(char)
    * 아니면 signed char BOOL (1 byte)
        * YES _objc_yes 아마 1
        * NO _objc_no 아마 0
    * C언어는 int 사용하는 경우도...
    * 
* **id**: 타입이랑 상관없이 담기 위해 void pointer 처럼 작용

* **interface** (상호작용할 수 있는 접점)
객체 지향에서는 객체에 encapsulation 된 부분 외에는 보여지는 부분(접점)을 통해서만 객체와 커뮤니케이션할 수 있음: 이 접점이 interface
interface로 선언하지 않으면 다른 객체가 볼 수 없음

* **self**: 자기 자신을 가리키는 포인터
```
// super에서 init해서 만든 포인터를 자기 포인터에 담음
init: self = [super init]; 
```

* **생성자**: 내가 사용할 (포함관계에 있는)객체들을 만듦 - init, self를 반환하는 의미는 메모리 관리
* 
* **소멸자**: 내가 사용한 객체들을 정리함
객체 인스턴스——————————————               ————————————————    
self ——>   |  ownership   | —alloc/init——>|              |
           |              |               |              |
           ————————————————               ————————————————    
               갖고 있는 객체들을 dealloc 전에 release
               원칙상 갖고 있는 객체들은 strong, 
              참조만 하는 객체는 weak로 넣어서 명시적으로 관리해야 함

* **auto release pool**
    * 다른 객체에게 ownership을 넘기기 쉽도록 잠시 넣어두는 풀
    * new, alloc, copy로 만들지 않으면 ownership을 갖지 않음
    * auto release pool를 관리하는 thread가 따로 돌기 때문에 언제 소멸될지 예측할 수 없음
* class loader: 클래스도 로딩 가능, 로딩하면 heap에 생김(코드는 코드 영역에..)