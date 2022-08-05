1. Base - for Inherit 繼承用
   *  GenericRepository - 通用InMemory資料庫
   *  DomainEvent - 所有Event要繼承它
   *  DomainEventHandler - 所有EventHandler要繼承它
2. Interface - 通用介面
   *  IDomainEventBus - EventBus 
      * Post DomainEvent
      * Register DomainEvent
   *  IEntity<T> - A Entity with id
   *  ITimeProvider - 取得時間相關數值
      * GetDeltaTime
      * GetTotalTime
   *  ITimerSystem - 註冊計時器 Timer
      * GetElapsedTime(string id);
      * GetRemainingTime(string id);
      * IsTimerExist(string id);
      * RegisterOnceCallBack(string id , float time , Action callback);
      * UnRegisterOnceCallBack(string id);
   *  Usecase 
      * IRepository<T> - Generic repository 通用儲存庫