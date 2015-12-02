### Frame vs Bound
* origin (x,y): 기준점, 기본은 좌상단
* size (width, height): 사이즈
* frame 좌표는 상대 좌표, 부모 뷰를 기준으로 함
* bound는 자기 프레임 내에서 상대 좌표로 클리핑을 할 수 있음 - 이 원리로 스크롤 구현 가능, 가지고 있는 서브 뷰들을 원하는 규격으로 크롭해서 보여줌
* layer: 모든 뷰들은 Layer-backed로 되어 있음 = 기본으로 Layer가 깔려 있음, 뷰에 layer를 더 추가하거나 shape 마스킹을 할 수 있음, 조건은 clipToBound를 켜야 함

```
imageview.layer.cornerRadius = 10
```

### NSURLRequest
* NSURL: URL을 만듦
* NSURLRequest: url로 리퀘스트를 만들 수 있음
* NSURLConnection: Request를 보냄 (여러번 가능) - connection 객체가 유지되면 cookie는 유지됨, 그러나 모바일은 토큰을 주로 사용, 한번 주고 받으면 그 다음에는 헤더에 토큰을 달아서 요청하는 방식 (찾아볼 것)
```
NSData* responseData = [NSURLConnection sendSynchronousRequest:request
returningResponse:&response errror:nil
```
* responseData: body 부분 (cf. response 객체는 header)
```
NSString* json_string = [[NSString alloc] initWithData:responseData
encoding:NSUTF8StringEncoding];
```
* Serialize 객체: iOS 7부터 추가
```
NSJSONSerialization JSONObjectWithData:responseData
options:NSJSONReadingAllowFragments error:nill];
```
* 라이브러리: AFNetworking (찾아볼 것)

### MVC
* network 객체는 주로 singleton으로 만듦[detail](www.galloway.me.uk/tutorials/singleton-classes/)

### Delegate
* 결정해야할 일이 있을 때 결정을 할 객체를 위임하는 것
텍스트 필드에 입력하다가 빠져나가고 싶을 때 내 코드로 빠져나갈 수 있는지 물어보는 객체를 만들어 놓음
* 물어보는 방식들은 인터페이스로 이미 지정돼 있음<br />
ex. AppDelegate, 앱이 어떤 상태일 때마다 물어볼 것인지 지정돼 있음 - 프로토콜
( 이 클래스는 이 델리게이트 인터페이스를 구현할 거고 델리게이트 객체로 등록할 것임)
* 행동은 구현하지만 호출은 직접하지 않음 = 콜백함수, 이벤트 핸들러
* 이런 콜백 함수들의 집합이 델리게이트
* 물어봐야 하는 것이 여러 개이므로 아예 객체로 만듦<br />
ex. 모달 창을 열고 입력을 받고 창을 닫으면 선택 결과가 반영돼야 할 경우, 물어봐야 할 대상을 델리게이트로 지정, self 포인터를 지정하고 참조하고 있다가 닫을 때 self에 물어봄
* A 뷰 컨트롤러가 B 뷰 컨트롤러를 부르고, B의 delegate에 A의 포인터를 넣어둠 (delegate=ptr A) B의 헤더에 필요한 메서드들을 선언해두고, A의 프로토콜에 <>로 넣고, 구현은 A에 하고, B에서는 [self.delegate 메시지] 
* table view는 delegete가 2가지, 화면에 데이터 뿌려주는 것은 dataSource(안드로이드 Adapter), 액션을 취하는 것은 delegate