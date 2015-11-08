### 메모리 관리

프로그램에서 중요한 리소스 중 하나인 메모리를 잘 관리해야 합니다.

오브젝트씨 및 코코아에서 메모리를 관리하는 방법으로 크게 두가지가 있습니다.
- 수동 : 참조 카운터 방식
- 자동 : automatic release counting , 가비지콜렉터(더 이상 지원되지 않음, 유물.....)
<br />

#### 참조 카운터

- 객체마다 가지고 있는 값으로, 몇개의 포인터가 해당 객체를 참조하고 있는지 나타냅니다.
    * alloc, new, copy로 인스턴스 생성시 -> 1개로 시작
    * retain method -> 1++
    * release method -> 1-- 
    * 참조카운터가 0이 되면 인스턴스가 해제된다.

* 인스턴스 속성 설정에 따른 참조카운터 방식
    - assign(default) : 참조카운터는 변화없이, 값이 대입된다.
    - retain : 참조카운터는 1 증가하고, 값이 대입된다.
        - -> assign only, retain보다 strong, weak를 쓰는 걸 권장합니다. => 할 수 있는 한 메모리관리를 자동으로
    - copy: 같은 인스턴스를 복제하고, 값이 대입된다. 따라서 원래의 객체와 새로 복제된 객체 모두 변화하지 않은 같은 참조 카운터를 가진다.

* **alloc,new,copy,retain <-> release !!!** <br />
메모리누수를 막기 위해, alloc,new,copy,retain메소드가 불린 객체는 반드시 release메소드를 호출해야 합니다.
- release의 방법
   * release method ex) [instance release]
   * 객체를 autorelease pool에 등록해 놓기.
 
#### ARC

컴파일러가 retain, release 메소드르 자동으로 호출하여 객체의 참조카운터를 관리해준다.

* @autoreleasepool { } 사용 / NOT NSAutoreleasepool 메소드, [instance autorelease]

* 자동 참조 카운팅 관리 규칙
    - 프로퍼티 속성
        - retain, copy는 사용하지 않는다. retain 속성의 성질을 이용해야 한다면, strong을 사용합니다.
        - assign 대신에 weak를 사용합니다. ex) __weak NSString *s 
    - 약한 참조(in ARC 어장)와 강한 참조(out of ARC 어장)
        - 강한참조 : 참조 카운터 값에 영향을 준다. ex)__strong NSString *s1(default)
        - 약한참조 : 참조 카운터 값에 영향을 주지 않는다. ex) __weak NSString *s2(NECESSARY to express the keyword '__weak')