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
      * GetElapsedTime(string id) 取得計時器經過時間
      * GetRemainingTime(string id) 取得計時器剩餘時間
      * IsTimerExist(string id) 查詢計時器是否存在
      * RegisterOnceCallBack(string id , float time , Action callback) 註冊一個計時器 , id 可自行給
      * UnRegisterOnceCallBack(string id) 解除註冊計時器，給予註冊的id
   *  Usecase 
      * IRepository<T> - Generic repository 通用儲存庫