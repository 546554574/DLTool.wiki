### 使用说明
以MainActivity为例
+ 创建MainActivityView继承DLBaseView
```
interface MainActivityView:DLBaseView {

}
```
+ 创建MainActivityPresenter继承DLBasePresenterImpl
```
class MainActivityPresenter:DLBasePresenterImpl<MainActivityView>() {

}
```
+ 创建MainActivity继承DLBaseActivity
```
class Main:DLBaseActivity<MainActivityView,MainActivityPresenter>(),MainActivityView {
    override val layout: Int
        get() = R.layout.activity_main  //布局文件
    override val titleStr: String?
        get() = "首页"  //页面标题，返回""或者null则不显示

    override fun initPresenter(): MainActivityPresenter {
        return MainActivityPresenter()  //返回当前presenter
    }

    override fun init(savedInstanceState: Bundle?) {
        //业务逻辑
    }

    override fun initEventAndData() {
        //监听事件
    }
}
```