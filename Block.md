- perform selector
    * 아규먼트 1개밖에 못쓰지만 스레드를 지정해서 메시지를 보낼 수 있음
    * 스케줄링 상 잠자고 있는 백그라운드 스레드를 wake-up할 수 있음
    * 최근에는 GCD나 블럭 API를 많이 사용
# block
- block 등장 이전에는 작업 단위가 스레드였음
- block 도입 이후 운영체제의 스케줄링 단위가 블럭으로 작아짐 = 함수 단위 스케줄링 패러다임
- 운영체제가 CPU 개수에 맞는 스레드를 갖고 있고 스레드 내부에는 큐를 배치해서 블럭이 들어오면 분산을 하거나 순서대로 스레드에 넣어줄 수 있음
- 스레드를 직접 지정할 필요 없이 큐와 블럭만으로 스케줄링 가능
- 큐를 관리해주는 객체가 Grand Central Dispatch(GCD), 이 안에 들어가는 함수들이 Block
- C 표준에서 추가됨, 람다 표현식의 구현체 개념
```
^{}
```

```
- 함수 포인터는 *로 선언, 블럭은 ^로 선언하는데 이름이 없음 = anonymous function
    
```
/// function
int my_cmp(int a, int b) {
    return a - b;
}

void sort(int *, int, func_t);

sort(array, 10, my_cmp);

/// block
^(int a, int b) {
    return a - b;
}

void sort(int *, int, block_t);

sort(array, 10, ^(int a, int b) {
    return a - b;
});

```

- 블럭을 선언할 때는 실행되지 않는 상태이며, 나중에 불러서 사용하게 됨
- 이름은 옵셔널임
- 함수는 호출하는 순간 스택에 쌓이고 실행되지만, 블럭은 불리는 순간에 동작하지 않고 내부에서 불릴 때 실행됨

- type inferred: 리턴 타입을 사용하지 않으면 구문이나 리턴 타입을 보고 예측을 해주지만 가능한 명시적으로 선언해줄것
- synchronous excution

```
// return이 false인 동안에는 계속 불리고 true이면 찾았으므로 더이상 부르지 않는 동작을 구현할 수 있음, 실행하는 주체는 mySet
[mySet objectPassingTest: ^(id obj, BOOL *stop) {
   return [obj testValue: value];
}

// for each와 같은 문법
[aDictionary enumerateKeysAndObjectsUsingBlock: ^(id k, id v, BOOL *stop) {
    NSLog(@"%@ => "@", k, v);
}];
```

- callback: 델리게이트를 선언하면서 델리게이트 메서드에 구현해야 할 콜백 관련 메서드를 블럭으로 구현해서 넘김
```
// 끝난 다음에 백그라운드에 들어가기 전에 해야 할 일들을 부르면 백그라운드에서 나오면 불림?
[application beginBackgroundTaskWithExpirationHandler: ^

```

- asynchronouse execution: 등록만 해놓고 빠져 나간 후 오퍼레이션큐가 꺼내서 작업함

```
[operationQueue addOperationWithBlock: ^{
   //
}
```
- 락 없는 exclusion: 보통 뮤텍스나 세마포로 임계구역을 막지만 블럭을 사용하면 cuncurrent queue가 아닌 이상 대부분 큐에 들어가서 순차적으로 실행되므로 락을 걸 필요가 없음 

```
// thread a
dispatch_asynce(queue, ^{ ... });
```
- 블럭은 지역 변수를 카피하므로 상수처럼 사용됨, 내부 변수를 안에서 사용하려면 블럭 안에서 사용할 변수 앞에 __block을 붙임

```
__block int x = 123;

void (^printXAndY)(int) = ^(int y) {
   x = x + y;
   printf("%d %d\n", x, y);
};

printXAndY(456); // 결과는 579 456