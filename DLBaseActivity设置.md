## DLBaseActivity的一些参数设置

```
 DLTool.init(this) //使用时候需要注册
            .setActivityConfig(DLActivityConfig.Builder()
                .setLoadingColor(Color.YELLOW)  //设置loading的颜色
                .setLoadingXml(R.layout.layout_loading_xml) //设置loading的布局文件
//                .setCustomTitleView(CustomTitleView()) //不使用默认的title样式，而是直接直接使用自己的样式
                .setDefaultTextGravity(Gravity.CENTER_VERTICAL) //设置title的位置
                .setDefaultTitleBgColor(Color.BLUE) //设置标题的背景颜色
                .setDefaultTextColor(Color.WHITE) //设置标题的文本颜色
            ) //设置DLBaseActivity参数设置
```