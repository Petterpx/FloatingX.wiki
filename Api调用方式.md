## 整体框架

- **FloatingX.xxx** 对应全局悬浮窗管理器
- **ScopeHelper**  对应局部悬浮窗管理器
### Helper构建器层

- **BasisHelper**  通用构建器
- **AppHelper** App级构建器
- **ScopeHelper** 局部构建器

### 控制器接口层

- **IFxControl** 基础控制器
- **IFxAppControl** App级特有控制器
- **IFxScopeControl** 局部特有控制器
- **IFxHelperControl**  config配置控制器

### 控制器具体实现类

- **FxAppControlImpl**   App控制器实现类
- **FxBasisControlImpl** 基础控制器实现类
- **FxViewControl**  局部控制器实现类

所有控制器默认都实现了基础控制器接口,并且各自实现了相应的特有控制器，以此分隔不同功能。



## 全局悬浮窗管理

**kotlin**

```kotlin
FloatingX.init {
        setContext(this@CustomApplication)
        setLayout(R.layout.item_floating_new)
  			addBlackClass(
                MainActivity::class.java,
                NewActivity::class.java,
                ImmersedActivity::class.java
         )
  	//只有调用了show,才会监听app-lifecycle,后续会自动插入activity中
        show()
}
```

**Java**

```java
AppHelper helper = AppHelper.builder()
        .setContext(application)
        .setLayout(R.layout.item_floating)
        .build();
FloatingX.init(helper);
```



## 局部悬浮窗管理

#### 通用创建方式

**kotlin**

```kotlin
ScopeHelper.builder {
  setLayout(R.layout.item_floating)
}.toControl(activity)
```

**kt && java**

```kotlin
ScopeHelper.builder()
            .setLayout(R.layout.item_floating)
            .build()
            .toControl(activity)
            .toControl(fragment)
            .toControl(viewgroup)
```

#### 对kotlin的扩展支持

##### activity创建悬浮窗

```kotlin
private val activityFx by activityToFx(activity) {
    setLayout(R.layout.item_floating)
}
```

##### fragment创建悬浮窗

```kotlin
private val fragment by fragmentToFx(fragment) {
    setLayout(R.layout.item_floating)
}
```

##### viewGroup创建悬浮窗

```kotlin
private val viewFx by createFx({
        init(viewGroup)
    }) {
        setLayout(R.layout.item_floating)
        setEnableLog(true, "main_fx")
    }
```

##### 快速创建任意作用域悬浮窗

```kotlin
private val customCreateFx by createFx {
    setLayout(R.layout.item_floating)
    build().toControl(activity)
    build().toControl(fragment)
    build().toControl(viewgroup)
}
```

## Api总览：

### Helper 构建器总览 :

```kotlin
FloatingX.init {
            // 设置context
            setContext(this@CustomApplication)
            // 设置悬浮窗layout
            setLayout(R.layout.item_floating)
            // 设置悬浮窗默认方向
            setGravity(Direction.RIGHT_OR_BOTTOM)
            // 设置是否启用日志
            setEnableLog(true)
            // 启用辅助方向
            setEnableAssistDirection(0f, 0f, 0f, 100f)
            // 设置x轴默认坐标
	    setX()
            // 设置y轴默认坐标
	    setY()
            // 设置启用边缘吸附
            setEnableEdgeAdsorption(true)
            // 设置边缘偏移量
            setEdgeOffset(10f)
            // 设置启用悬浮窗可屏幕外回弹
            setEnableScrollOutsideScreen(true)
            // 设置辅助方向辅助
            // 设置点击事件
            setOnClickListener { }
            // 设置view-lifecycle监听
	    setViewLifecycle()
            // 设置启用悬浮窗位置修复
            setEnableAbsoluteFix(true)
            // 设置启用动画
            setEnableAnimation(true)
            // 设置启用动画实现
            setAnimationImpl(FxAnimationImpl())
            // 设置方向保存impl
            setSaveDirectionImpl(FxConfigStorageToSpImpl(applicationContext))
  	    // 使用默认
	    defaultSaveDirection(applicationContext)
            // 设置底部偏移量
            setBorderBorderMargin(100f)
            // 设置顶部偏移量
            setTopBorderMargin(100f)
            // 设置左侧偏移量
            setLeftBorderMargin(100f)
            // 设置右侧偏移量
            setRightBorderMargin(100f)
            // 设置悬浮窗LayoutParams
	    setLayoutParams()
  
  	    // App级特有构建方法
            // 设置要显示的activity
            addBlackClass(
                MainActivity::class.java,
                ImmersedActivity::class.java
            )
            // 设置tag-Activity,标记了black的activity会回调
            setTagActivityLifecycle {
              	//onCreated 回调
                onCreated { activity, bundle ->
                }
              	//onResumes 回调
                onResumes { }
            }
            setEnableLog(true)
            // 只有调用了show,默认才会启用fx,否则fx不会自动插入activity
	    show()
        }
```



### 悬浮窗控制器 - IFxControl

```kotlin
//隐藏悬浮窗
hide()
//关闭悬浮窗,会清除悬浮窗view
cancel()
//当前是否显示
isShow()
//刷新view
updateView {}
//获取传递进去的layout对应的view
getView()
//获取悬浮窗view
getManagerView()
//获取悬浮窗holder
getManagerViewHolder()

//点击事件回调
setClickListener {}
setClickListener(500L) {}
//设置新的悬浮窗view
updateManagerView(R.layout.item_floating_new)
//配置控制器
helperControl
```

### 配置控制器 - IFxHelperControl

```kotlin
activityFx.helperControl.enableEdgeAdsorption(true, lazyStart = true)
activityFx.helperControl.enableAbsoluteFix(enable = true)
activityFx.helperControl.enableAnimation(true, FxAnimationImpl())
activityFx.helperControl.enableAnimation(true)
activityFx.helperControl.enableEdgeRebound(true)
activityFx.helperControl.setBorderMargin(0f, 0f, 0f, 0f)
activityFx.helperControl.setEdgeOffset(10F)
activityFx.helperControl.setSaveDirection(FxConfigStorageToSpImpl(this))
activityFx.helperControl.setScrollListener()
activityFx.helperControl.setViewLifecycleListener()
```


