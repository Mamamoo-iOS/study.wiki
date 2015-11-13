### method summary

* access modifier 가 없다 , ALL public
    -  protected method : category
    -  private method : ONLY in implementation file
    -  private valuable : 
* method naming convention 
    - 약어 비추 ex)
    - 파라미터이름도 넣어주세요 ex) turnByAngle not turn
    - 구체적인 리턴 값을 알려주세요. ex) sharedCar, fasterCar
* Selector
    - [Target-action](https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/TargetAction.html) design pattern의 기본이 되는 요소이다.
    - 동적 타입 시스템을 가능하게 해준다!
    - 변수를 만드는 두가지 방법
        1. SEL stepOne = NSSelectorFromString(@"startEngine");
        2. SEL stepTwo = @selector(driveForDistance:);
    - respondsToSelector:로 메소드가 있는지 미리 확인할수 있어, 에러를 줄여준다.
         - if ([porsche respondsToSelector:stepThree]) {}
    - performSelector:(withObject:)로 invoke할 수 있어요.
         -  [porsche performSelector:stepThree
                          withObject:[NSNumber numberWithDouble:90.0]
                          withObject:[NSNumber numberWithBool:YES]];
