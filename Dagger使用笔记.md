# @Inject 标注

## 1、对象类型必须为实体类型，不能为抽象类型

正确：  
 
`@Inject MainPresenter presenter;`

错误：

`@Inject MainContract.Presenter presenter;`
