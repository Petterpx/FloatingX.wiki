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