# 简介
这是一款关于天气的APP，动态天气背景(10*2种天气效果，每种区分白天和夜间)、一周天气曲线图、24H曲线图、空气质量/风速/日出日落图等。

# 特性
1.Dynamic Weather Background | 动态天气背景：多达10*2种天气效果（区分白天和夜间），60FPS的SurfaceView，切换时平滑渐变
2.Custom Weather Views | 天气相关自定义View：一周天气曲线图、24H曲线图、空气质量/风速/日出日落图等
3.Custom ViewPager/PagerTitleStrip/EdgeEffect | 自定义的ViewPager/PagerTitleStrip/EdgeEffect：改写support中ViewPager，配套阻尼弹性越界效果(EdgeEffect)和标题指示器4.(PagerTitleStrip)
4.Sunny PullRefreshLayout | 为刷新天气而生的下拉刷新：based on baoyongzhang/android-PullRefreshLayout(基于support的SwipeRefreshLayout封装了下拉状态)，自己写了个SunDrawable即下拉状态指示器
5.LabelSpinner | 多选项的设置菜单：说实话PopupMenu太不好用了

#项目包介绍
-com.android.weather
    + adapter	  //数据源，可以给AdapterView提供数据，并根据数据创建对应的UI，可以通过调用AdapterView的setAdapter方法使得AdapterView将Adapter作为数据源。
    + api //管理类，用于统一管理View和Presenter的接口 （数据处理请求，回调）
    +dynamicweather //动态背景绘制
        +entity// 模型model，Serializable序列化类
    +utils
        - db                  //数据库创建，读取，搜索
        - http               //网络请求
        - preference    //简单数据保存
        - file                //文件保存
        - string          //字符串处理，格式化
    + widget           //自定义组件 (小部件)
    - AppManager.java        //Activity管理类
    - WeatherApplication.java  //Application类
    - WeatherFragment.java    //显示天气信息的片
    - CityManagerActivity.java // 城市管理类
    - CityPickerActivity.java //城市选择 （定位和热门城市）

# 采用的开源库
RxJava
OKHttp3
GSON
BAIDULBS
QuciiSDK

效果图展示
![](https://github.com/wanhaifeng19891030/Weather/blob/master/%E6%95%88%E6%9E%9C%E5%9B%BE.png)

