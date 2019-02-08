## 基本介紹
Room 是一個 SQLite 的對應函式庫，其簡化了在Android中建立SQL的繁瑣步驟<br>
只需要建立三大組件Entity、Dao、RoomDatabase，其餘的溝通會由系統自動完成<br>
也提供對於SQL語法的編譯，讓開發者在Run之前可以發現問題

## 相依庫管理
```
dependencies {
    //Room 在 Runtime 使用
    implementation "android.arch.persistence.room:runtime:1.0.0"
    //用於 auto gen code 用的 compiler， map annotation 然後 gen code
    annotationProcessor 'android.arch.persistence.room:compiler:1.0.0'
    //Annotation 寫在 Kotlin 中需要加入，另外要加入 apply plugin: 'kotlin-kapt'
    kapt "android.arch.persistence.room:compiler:1.0.0"
    //測試用
    testImplementation "android.arch.persistence.room:testing:1.0.0"
}
```

## 建立Entity
在這裡我們可以定義SQL中的表與列...ToBeContinue

## 參考資料
[Kotlin + Room 使用初體驗](https://medium.com/jastzeonic/kotlin-room-%E4%BD%BF%E7%94%A8%E5%88%9D%E9%AB%94%E9%A9%97-f3af4f8ddc80)<br>
[Android Room Library 簡單使用](https://juejin.im/entry/59835b34f265da3e252a06e1)<br>
[快速掌握Room數據庫框架（附Demo）](https://www.jianshu.com/p/72c8efc3ad87)<br>
[安卓架構组件(6)-Room持久化類庫](https://www.jianshu.com/p/587f48dccf0a?utm_campaign=maleskine&utm_content=note&utm_medium=seo_notes&utm_source=recommendation)<br>
[Room Persistence Library（官方翻譯）](http://www.jcodecraeer.com/a/anzhuokaifa/androidkaifa/2017/0525/7971.html)<br>


