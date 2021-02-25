## v2.3.0
> okone-gradle-plugin version: 2.3.0
- 【优化】OkOneTransform支持增量编译

## v2.2.1
> okone-gradle-plugin version: 2.2.1
- 【修复】修复OkHttpClient.Builder的基本类型参数判断的错误逻辑

## v2.2.0
> okone-gradle-plugin version: 2.2.0
- 【功能】支持添加全局Interceptor和NetworkInterceptor

## v2.1.0
> okone-gradle-plugin version: 2.1.0
- 【功能】支持单独设置全局EventListener

## v2.0.1
> okone-gradle-plugin version: 2.0.0
- 【优化】优化织入部分的代码

## v2.0.0
> okone-gradle-plugin version: 2.0.0
- 【优化】使用kotlin和ASM整体重构

## v1.0.0
> okone-gradle-plugin version: 1.0.0
- 【功能】更新混淆规则

## v0.5.0
> okone-gradle-plugin version: 0.4.0
- 【优化】剔除部分反射调用操作，改为直接调用的方式

## v0.4.0
> okone-gradle-plugin version: 0.3.0
- 【功能】支持对请求Request设置优先级，尽可能让高优先级请求任务先发起

## v0.3.1
> okone-gradle-plugin version: 0.2.0
- 【修复】预建连回调失败错误

## v0.3.0
> okone-gradle-plugin version: 0.2.0
- 【优化】优化OkHttpClient$Builder的比较逻辑

## v0.2.0
> okone-gradle-plugin version: 0.1.0
- 【功能】支持接入方传入url进行预建连

## v0.1.2
> okone-gradle-plugin version: 0.1.0
- 【功能】收敛不同组件中的OkHttpClient实例，根据不同OkHttpClient.Builder的配置进行复用