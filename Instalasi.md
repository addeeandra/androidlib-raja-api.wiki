## Instalasi

Cara menambahkan library ini ke Project Android Studio Anda.

1. Tambahkan _maven repository_ di _root_ `build.gradle`
```gradle
allprojects {
  repositories {
    //...
    maven { url "https://jitpack.io" }
  }
}
```
2. Tambahkan _dependencies_ pada `build.gradle` di tingkat _module_
```gradle
dependencies {
  //...
  implementation 'com.github.inibukanadit:raja-api:x.x.x'
  //...
}
```