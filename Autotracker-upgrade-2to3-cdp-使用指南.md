# Autotracker-upgrade-2to3-cdp 使用指南

如果您属于以下情形，可以使用此指南：

1. 已集成`CDP 2.x 埋点SDK`
2. 想从 `埋点SDK` 迁移至 `无埋点SDK`
3. 想迁移到`3.x版本`

## 集成步骤

1. 参考 [无埋点 SDK集成文档](https://growingio.github.io/growingio-sdk-docs/docs/android/base#%E9%9B%86%E6%88%90%E6%97%A0%E5%9F%8B%E7%82%B9sdk)添加依赖。

2. 在 module 级别的 build.gradle 文件中添加com.growingio.android.autotracker插件、autotracker依赖。


```java
implementation 'com.growingio.android.sdk.upgrade:autotracker-upgrade-2to3-cdp:1.1.0'
```

3. 参考 [无埋点 SDK集成文档](https://growingio.github.io/growingio-sdk-docs/docs/android/base#%E9%9B%86%E6%88%90%E6%97%A0%E5%9F%8B%E7%82%B9sdk) 进行后续集成，并在SDK初始化之前，添加upgrade初始化代码
```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        //请初始化upgrade, 将进行本地数据的迁移, 如 userId、deviceId
        GrowingIO.getInstance().upgrade(this);

        //初始化SDK
        ...
    }
}
```

## 常见问题
Q1. 运营SDK适配版本有什么要求？

A: GrowingIO 采集SDK 在3.0及以上版本，GrowingIO 运营SDK 版本建议使用1.5.2及以上。
