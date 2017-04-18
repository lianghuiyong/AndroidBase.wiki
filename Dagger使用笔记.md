# @Inject 标注

## 1、对象类型必须为实体类型，不能为抽象类型

正确：  
 
`@Inject MainPresenter presenter;`

错误：

`@Inject MainContract.Presenter presenter;`

## 2、方法参数必须为实体类型，不能为抽象类型

正确：  
 
```
    @Inject
    public TestRepository(@Local TestLocalDataSource mTestLocalDataSource, @Remote TestRemoteDataSource mTestRemoteDataSource) {
        this.mTestRemoteDataSource = mTestRemoteDataSource;
        this.mTestLocalDataSource = mTestLocalDataSource;
    }
```

错误：

```
    @Inject
    public TestRepository(@Local TestApi mTestLocalDataSource, @Remote TestApi mTestRemoteDataSource) {
        this.mTestRemoteDataSource = mTestRemoteDataSource;
        this.mTestLocalDataSource = mTestLocalDataSource;
    }
```