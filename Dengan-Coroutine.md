## Penggunaan - _Kotlin Coroutines_

#### Inisialisasi Coroutine Service
```kotlin
val mApiInstance = WilayahApiCoroutineService.instance()
```

## Penggunaan API

Letakkan fungsi dibawah didalam Coroutine, seperti  `GlobalScope.launch { ... }` atau `GlobalScrope.async { ... }`

#### API : Mendapatkan Kode Unik
```kotlin
  val result = mApiInstance.getKodeUnik().await()
  val uniqueCode = WilayahApi.getUniqueCode(result)
  // save the unique code somewhere
```

#### API : Mendapatkan Daftar Provinsi
```kotlin
  val result = mApiInstance.getProvinsi(uniqueCode).await()
  val provinces = WilayahApi.getAreaList(result) // List<Area>
```

#### API : Mendapatkan Daftar Kabupaten
```kotlin
  val result = mApiInstance.getKabupaten(uniqueCode, provinceId).await()
  val cities = WilayahApi.getAreaList(result) // List<Area>
```

#### API : Mendapatkan Daftar Kecamatan
```kotlin
  val result = mApiInstance.getKecamatan(uniqueCode, kabupatenId).await()
  val districts = WilayahApi.getAreaList(result) // List<Area>
```

#### API : Mendapatkan Daftar Kelurahan
```kotlin
  val result = mApiInstance.getKelurahan(uniqueCode, kecamatanId).await()
  val villages = WilayahApi.getAreaList(result) // List<Area>
```

## Contoh
Contoh sederhana :
```kotlin
  GlobalScope.launch(Dispatchers.Main) {
    val result = mApiInstance.getKodeUnik().await()
    val uniqueCode = WilayahApi.getUniqueCode(result)

    val result = mApiInstance.getProvinsi(uniqueCode).await()
    val provinces = WilayahApi.getAreaList(result) // List<Area>

    mMvpView.showProvinces(provinces) // Contoh menampilkan
  }
```

Contoh di Presenter :
```kotlin
class ProvinceListPresenter(
  private val mView: ProviceListContract.View
) : ProvinceListContract.Presenter {

  private lateinit var mUniqueCode: String
  
  fun loadProvinceList() {
    GlobalScope.launch(Dispatchers.Main) {
      val uniqueCode = getUniqueCode()

      val result = mApiInstance.getProvinsi(uniqueCode).await()
      val provinces = WilayahApi.getAreaList(result) // List<Area>

      mView.showProvinces(provinces)
    }
  }

  private fun getUniqueCode(): Deferred<String> = GlobalScope.async {
    if (!::mUniqueCode.isInitialized) {
      val result = mApiInstance.getKodeUnik().await()
      mUniqueCode = WilayahApi.getUniqueCode(result)
    }
    return mUniqueCode
  }
  
}
```