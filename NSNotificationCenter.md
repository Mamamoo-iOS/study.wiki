* Observer Pattern 중 하나
* object는 관계를 몰라도 노티 센터에만 알려주면 노티 센터가 Observer들에게 Broadcast
* Observer는 Notification Name과 Sender를 등록해서 필요한 것만 등록함 e.g. 모두 가져오려면 nil nil, 단 아이폰도 쓰니까 Observer가 알아서 분류해내야 함

```
[NSNotificationCenter defaultCenter] postNotificationName:@"DataModelChanged" object:self];
[NSNotificationCenter defaultCenter] postNotificationName:@"DataModelChanged" 
                                                  object:self
                                                  userInfo:@{@"userInfo":@"",
                                                             @"data":@"",
                                                             @"image":@"xxxx"}];
```

```
// controller의 viewDidLoad에서
[[NSNotificationCenter defaultCenter] addObserver:self
                                      selector:@selector(didReceiveNotification:)
                                      name:@"DataModelChanged"
                                      object:nil];
                                      
DataModel *model = [[DataModel alloc] init];
[model getTipList];
```

```
// 새 매서드 생성
-(void)didReceiveNotification:(NSNotification*)notification {
  if ([notification.name isEqualToString:@"DataModelChanged"]) {
    [model getTipAtIndex:0];
  }
}
```