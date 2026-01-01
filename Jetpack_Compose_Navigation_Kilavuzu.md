# Android Jetpack Compose Navigation - Kapsamlı Kılavuz (100 Bölüm)

## İçindekiler
- [Bölüm 1: Giriş](#bölüm-1-giriş)
- [Bölüm 2: Navigation Kütüphanesi Nedir?](#bölüm-2-navigation-kütüphanesi-nedir)
- [Bölüm 3: Navigation Component'in Avantajları](#bölüm-3-navigation-componentin-avantajları)
- [Bölüm 4: Bağımlılık Ekleme](#bölüm-4-bağımlılık-ekleme)
- [Bölüm 5: Temel Navigation Yapısı](#bölüm-5-temel-navigation-yapısı)
- [Bölüm 6: NavController Nedir?](#bölüm-6-navcontroller-nedir)
- [Bölüm 7: NavHost Oluşturma](#bölüm-7-navhost-oluşturma)
- [Bölüm 8: İlk Composable Screen](#bölüm-8-ilk-composable-screen)
- [Bölüm 9: Route (Yol) Kavramı](#bölüm-9-route-yol-kavramı)
- [Bölüm 10: Basit Navigasyon Örneği](#bölüm-10-basit-navigasyon-örneği)
- [Bölüm 11: NavController'ı State Hoisting ile Kullanma](#bölüm-11-navcontrollerı-state-hoisting-ile-kullanma)
- [Bölüm 12: rememberNavController() Kullanımı](#bölüm-12-remembernavcontroller-kullanımı)
- [Bölüm 13: navigate() Fonksiyonu](#bölüm-13-navigate-fonksiyonu)
- [Bölüm 14: popBackStack() - Geri Dönme](#bölüm-14-popbackstack---geri-dönme)
- [Bölüm 15: navigateUp() Fonksiyonu](#bölüm-15-navigateup-fonksiyonu)
- [Bölüm 16: Argument (Parametre) Geçirme - Giriş](#bölüm-16-argument-parametre-geçirme---giriş)
- [Bölüm 17: Type-Safe Arguments Kullanımı](#bölüm-17-type-safe-arguments-kullanımı)
- [Bölüm 18: NavType Tanımlama](#bölüm-18-navtype-tanımlama)
- [Bölüm 19: Optional Arguments (Opsiyonel Parametreler)](#bölüm-19-optional-arguments-opsiyonel-parametreler)
- [Bölüm 20: Deep Link ile Navigation](#bölüm-20-deep-link-ile-navigation)

---

## Bölüm 1: Giriş

Jetpack Compose Navigation, modern Android uygulamalarında ekranlar arası geçişi yönetmek için kullanılan güçlü bir kütüphanedir. Bu kılavuz, Navigation Component'i sıfırdan ileri seviyeye kadar öğrenmenizi sağlayacak 100 bölümden oluşmaktadır.

Jetpack Compose Navigation'ın temel avantajları:
- **Type-safe navigation**: Derleme zamanında hata kontrolü
- **Declarative approach**: Bildirimsel yaklaşım
- **Deep linking**: Uygulama içi ve dışından direkt erişim
- **Animation support**: Yerleşik animasyon desteği
- **State management**: Otomatik state yönetimi

---

## Bölüm 2: Navigation Kütüphanesi Nedir?

Navigation Component, Android uygulamalarında ekranlar arası geçişleri (navigation) yönetmek için tasarlanmış bir Jetpack kütüphanesidir. Compose Navigation, bu kütüphanenin Compose UI için özel olarak uyarlanmış versiyonudur.

**Temel Bileşenler:**
- **NavController**: Navigation işlemlerini kontrol eden ana sınıf
- **NavHost**: Navigation graph'ın render edildiği container
- **NavGraph**: Ekranlar arasındaki bağlantıları tanımlayan graph
- **Routes**: Her ekranı temsil eden unique identifier'lar

**Sürümler:**
- `navigation-compose`: Compose Navigation için ana kütüphane
- Minimum Compose BOM: 2023.10.01 veya üzeri önerilir

---

## Bölüm 3: Navigation Component'in Avantajları

### 1. Type Safety
Compose Navigation, type-safe navigation desteği sunar. Bu sayede:
- Derleme zamanında hata yakalama
- Refactoring güvenliği
- IDE desteği ve autocomplete

### 2. Declarative API
Compose'in declarative yaklaşımıyla uyumlu:
```kotlin
NavHost(navController, startDestination = "home") {
    composable("home") { HomeScreen() }
    composable("profile") { ProfileScreen() }
}
```

### 3. Deep Linking
URL'ler veya Intent'lerle direkt ekranlara yönlendirme:
```kotlin
composable(
    "profile/{userId}",
    deepLinks = listOf(navDeepLink { uriPattern = "myapp://profile/{userId}" })
)
```

### 4. Animasyon Desteği
Yerleşik transition animasyonları ve özelleştirilebilir animasyonlar.

### 5. Test Edilebilirlik
NavController'ı mock'layarak kolay test yazılabilir.

---

## Bölüm 4: Bağımlılık Ekleme

### build.gradle.kts (Module level)

```kotlin
dependencies {
    // Compose Navigation
    implementation("androidx.navigation:navigation-compose:2.7.6")
    
    // Veya Compose BOM ile birlikte
    val composeBom = platform("androidx.compose:compose-bom:2023.10.01")
    implementation(composeBom)
    implementation("androidx.navigation:navigation-compose")
    
    // Type-safe args için (opsiyonel, ileride göreceğiz)
    implementation("androidx.navigation:navigation-compose:2.7.6")
}
```

### build.gradle.kts (Project level)

```kotlin
plugins {
    id("com.android.application") version "8.2.0"
    id("org.jetbrains.kotlin.android") version "1.9.20"
    
    // Type-safe args için
    id("androidx.navigation.safeargs.kotlin") version "2.7.6"
}
```

### Minimum SDK
- Min SDK: 21 (Android 5.0) veya üzeri

---

## Bölüm 5: Temel Navigation Yapısı

Navigation yapısı üç temel bileşenden oluşur:

```
┌─────────────────┐
│  NavController  │ ← Navigation işlemlerini kontrol eder
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    NavHost      │ ← Navigation graph'ı render eder
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   NavGraph      │ ← Ekranlar ve bağlantıları tanımlar
└─────────────────┘
```

**Basit bir örnek:**

```kotlin
@Composable
fun MyApp() {
    val navController = rememberNavController()
    
    NavHost(
        navController = navController,
        startDestination = "home"
    ) {
        composable("home") {
            HomeScreen(navController = navController)
        }
        composable("profile") {
            ProfileScreen()
        }
    }
}
```

---

## Bölüm 6: NavController Nedir?

NavController, Navigation sisteminin kalbidir. Tüm navigation işlemlerini yönetir.

**Temel Özellikler:**
- Navigate etme (ileri gitme)
- Geri dönme (back stack yönetimi)
- Current destination bilgisi
- Back stack'i yönetme

**Oluşturma:**

```kotlin
val navController = rememberNavController()
```

**Temel Fonksiyonlar:**

```kotlin
// İleri gitme
navController.navigate("destination")

// Geri dönme
navController.popBackStack()

// Up navigation
navController.navigateUp()

// Back stack'i temizle
navController.popBackStack("home", inclusive = false)

// Mevcut destination
val currentDestination = navController.currentBackStackEntry?.destination
```

**Önemli Not:** NavController, Compose state'i içinde tutulmalı ve `rememberNavController()` ile oluşturulmalıdır.

---

## Bölüm 7: NavHost Oluşturma

NavHost, navigation graph'ın render edildiği container composable'dır.

**Temel Kullanım:**

```kotlin
NavHost(
    navController: NavController,
    startDestination: String, // Başlangıç ekranı
    modifier: Modifier = Modifier,
    route: String? = null,
    builder: NavGraphBuilder.() -> Unit // Navigation graph tanımı
)
```

**Örnek:**

```kotlin
@Composable
fun AppNavigation() {
    val navController = rememberNavController()
    
    NavHost(
        navController = navController,
        startDestination = "home",
        modifier = Modifier.fillMaxSize()
    ) {
        // Navigation graph tanımları buraya gelecek
        composable("home") {
            HomeScreen()
        }
    }
}
```

**Parametreler:**
- `navController`: Navigation işlemlerini kontrol eden controller
- `startDestination`: Uygulama açıldığında gösterilecek ilk ekran
- `modifier`: Layout modifier'ları
- `route`: NavHost'un kendisinin route'u (nested navigation için)

---

## Bölüm 8: İlk Composable Screen

İlk ekranınızı oluşturalım. Basit bir HomeScreen örneği:

```kotlin
@Composable
fun HomeScreen(
    navController: NavController = rememberNavController()
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text(
            text = "Ana Sayfa",
            style = MaterialTheme.typography.headlineLarge
        )
        
        Spacer(modifier = Modifier.height(32.dp))
        
        Button(
            onClick = {
                navController.navigate("profile")
            }
        ) {
            Text("Profil'e Git")
        }
    }
}
```

**İpuçları:**
- NavController'ı parametre olarak almak daha test edilebilir yapar
- Default parameter ile `rememberNavController()` kullanabilirsiniz
- Production'da NavController'ı üst seviyeden geçirmek daha iyi bir pratiktir

---

## Bölüm 9: Route (Yol) Kavramı

Route, her ekranı benzersiz şekilde tanımlayan string değeridir.

**Basit Route:**

```kotlin
composable("home") { HomeScreen() }
composable("profile") { ProfileScreen() }
```

**Route Özellikleri:**
- Her route unique olmalıdır
- String literal veya sealed class kullanılabilir
- Type-safe navigation için sealed class önerilir (ileride göreceğiz)

**Route ile Navigate:**

```kotlin
navController.navigate("home")
navController.navigate("profile")
```

**İyi Pratik - Sealed Class Kullanımı:**

```kotlin
sealed class Screen(val route: String) {
    object Home : Screen("home")
    object Profile : Screen("profile")
    object Settings : Screen("settings")
}

// Kullanım
composable(Screen.Home.route) { HomeScreen() }
navController.navigate(Screen.Profile.route)
```

Bu yaklaşım refactoring'i kolaylaştırır ve type-safe navigation sağlar.

---

## Bölüm 10: Basit Navigasyon Örneği

İki ekran arasında basit bir navigasyon örneği:

```kotlin
@Composable
fun MyApp() {
    val navController = rememberNavController()
    
    NavHost(
        navController = navController,
        startDestination = "home"
    ) {
        composable("home") {
            HomeScreen(navController = navController)
        }
        composable("profile") {
            ProfileScreen(navController = navController)
        }
    }
}

@Composable
fun HomeScreen(navController: NavController) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("Ana Sayfa")
        
        Button(onClick = { navController.navigate("profile") }) {
            Text("Profil'e Git")
        }
    }
}

@Composable
fun ProfileScreen(navController: NavController) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("Profil Sayfası")
        
        Button(onClick = { navController.popBackStack() }) {
            Text("Geri Dön")
        }
    }
}
```

**Önemli Noktalar:**
- `navigate()` ile ileri gidilir
- `popBackStack()` ile geri dönülür
- NavController her iki ekranda da kullanılabilir

---

## Bölüm 11: NavController'ı State Hoisting ile Kullanma

NavController'ı üst seviyede tutmak (state hoisting), navigation state'ini merkezi yönetmek için önemlidir.

**Doğru Yaklaşım:**

```kotlin
@Composable
fun MyApp() {
    // NavController en üst seviyede oluşturulur
    val navController = rememberNavController()
    
    NavHost(
        navController = navController,
        startDestination = "home"
    ) {
        composable("home") {
            HomeScreen(
                onNavigateToProfile = {
                    navController.navigate("profile")
                }
            )
        }
        composable("profile") {
            ProfileScreen(
                onNavigateBack = {
                    navController.popBackStack()
                }
            )
        }
    }
}

@Composable
fun HomeScreen(
    onNavigateToProfile: () -> Unit
) {
    Button(onClick = onNavigateToProfile) {
        Text("Profil'e Git")
    }
}

@Composable
fun ProfileScreen(
    onNavigateBack: () -> Unit
) {
    Button(onClick = onNavigateBack) {
        Text("Geri Dön")
    }
}
```

**Avantajları:**
- Test edilebilirlik artar
- UI logic ile navigation logic ayrılır
- State yönetimi daha kontrollü olur

---

## Bölüm 12: rememberNavController() Kullanımı

`rememberNavController()` composable scope içinde NavController oluşturur.

**Temel Kullanım:**

```kotlin
@Composable
fun MyApp() {
    val navController = rememberNavController()
    // NavController bu composable scope'unda yaşar
}
```

**Önemli Notlar:**

1. **Composition Scope:**
```kotlin
@Composable
fun MyApp() {
    val navController = rememberNavController()
    // NavController, MyApp recompose olduğunda korunur
}
```

2. **ViewModel ile Kullanım:**
```kotlin
class MainViewModel : ViewModel() {
    // NavController'ı ViewModel'de tutmayın!
    // UI layer'da kalmalı
}

@Composable
fun MyApp(viewModel: MainViewModel) {
    val navController = rememberNavController()
    // Doğru yaklaşım
}
```

3. **Memory Management:**
- NavController, composition scope'u sona erdiğinde temizlenir
- Uygulama seviyesinde tutulmalıdır

---

## Bölüm 13: navigate() Fonksiyonu

`navigate()` fonksiyonu, belirtilen route'a gitmek için kullanılır.

**Temel Kullanım:**

```kotlin
navController.navigate("destination")
```

**Farklı Navigate Yöntemleri:**

1. **Basit Navigate:**
```kotlin
navController.navigate("profile")
```

2. **Navigate Options ile:**
```kotlin
navController.navigate("profile") {
    // Back stack'i temizle
    popUpTo("home") { inclusive = true }
    
    // Çoklu navigation'ı önle
    launchSingleTop = true
    
    // Animasyonları koru
    restoreState = true
}
```

3. **Lambda ile Navigate:**
```kotlin
navController.navigate("profile") {
    popUpTo(navController.graph.startDestinationId) {
        saveState = true
    }
    launchSingleTop = true
    restoreState = true
}
```

**Önemli Parametreler:**
- `launchSingleTop`: Eğer destination zaten back stack'in en üstündeyse, yeni instance oluşturma
- `popUpTo`: Back stack'ten belirli bir noktaya kadar temizleme
- `restoreState`: Önceki state'i geri yükleme

---

## Bölüm 14: popBackStack() - Geri Dönme

`popBackStack()`, back stack'in en üstündeki entry'yi kaldırarak geri dönmeyi sağlar.

**Temel Kullanım:**

```kotlin
navController.popBackStack()
```

**Farklı Kullanımlar:**

1. **Basit Geri Dönme:**
```kotlin
Button(onClick = { navController.popBackStack() }) {
    Text("Geri")
}
```

2. **Belirli Bir Route'a Geri Dönme:**
```kotlin
navController.popBackStack("home", inclusive = false)
// "home" route'una kadar back stack'i temizle
// inclusive = false: "home" dahil değil
// inclusive = true: "home" dahil (temizle)
```

3. **Conditional Pop:**
```kotlin
if (!navController.popBackStack()) {
    // Back stack boşsa (ör: ana ekrandaysak)
    // Uygulamadan çık
    finish()
}
```

**popBackStack() Return Değeri:**
- `true`: Geri dönme başarılı
- `false`: Back stack boş, geri dönülecek bir şey yok

---

## Bölüm 15: navigateUp() Fonksiyonu

`navigateUp()`, Android'in standart "Up" navigation davranışını sağlar.

**Kullanım:**

```kotlin
navController.navigateUp()
```

**popBackStack() ile Farkı:**

```kotlin
// navigateUp() - Up button davranışı
navController.navigateUp()
// Eğer back stack boşsa false döner
// App bar'daki up button için idealdir

// popBackStack() - Back button davranışı
navController.popBackStack()
// Sistem back button davranışını taklit eder
```

**Örnek - App Bar ile Kullanım:**

```kotlin
@Composable
fun ProfileScreen(navController: NavController) {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Profil") },
                navigationIcon = {
                    IconButton(onClick = { navController.navigateUp() }) {
                        Icon(Icons.Default.ArrowBack, "Geri")
                    }
                }
            )
        }
    ) { paddingValues ->
        // İçerik
    }
}
```

**İyi Pratik:**
- App bar up button için: `navigateUp()`
- Geri butonu için: `popBackStack()`

---

## Bölüm 16: Argument (Parametre) Geçirme - Giriş

Ekranlar arasında veri geçirmek için arguments kullanılır.

**Temel Syntax:**

```kotlin
composable(
    "profile/{userId}",
    arguments = listOf(
        navArgument("userId") { type = NavType.StringType }
    )
) { backStackEntry ->
    val userId = backStackEntry.arguments?.getString("userId")
    ProfileScreen(userId = userId)
}
```

**Navigate Ederken:**

```kotlin
navController.navigate("profile/123")
```

**Argument Tipleri:**
- `StringType`
- `IntType`
- `LongType`
- `FloatType`
- `BoolType`
- `ParcelableType`
- `SerializableType`

**Örnek - Kullanıcı ID ile Navigate:**

```kotlin
// Navigation graph
composable("profile/{userId}") { backStackEntry ->
    val userId = backStackEntry.arguments?.getString("userId") ?: ""
    ProfileScreen(userId = userId)
}

// Navigate
navController.navigate("profile/12345")
```

---

## Bölüm 17: Type-Safe Arguments Kullanımı

Type-safe arguments, derleme zamanında güvenli argument geçişi sağlar.

**Kotlin DSL ile Type-Safe Navigation:**

```kotlin
// 1. Sealed class ile route tanımla
sealed class Screen(val route: String) {
    object Home : Screen("home")
    data class Profile(val userId: String) : Screen("profile/{userId}") {
        fun createRoute(userId: String) = "profile/$userId"
    }
}

// 2. Navigation graph
composable(
    route = Screen.Profile("").route,
    arguments = listOf(
        navArgument("userId") { type = NavType.StringType }
    )
) { backStackEntry ->
    val userId = backStackEntry.arguments?.getString("userId") ?: ""
    ProfileScreen(userId = userId)
}

// 3. Navigate
navController.navigate(Screen.Profile("12345").createRoute("12345"))
```

**Daha İyi Yaklaşım - Extension Function:**

```kotlin
sealed class Screen(val route: String) {
    object Home : Screen("home")
    
    object Profile : Screen("profile/{userId}") {
        fun createRoute(userId: String) = "profile/$userId"
    }
}

// Kullanım
navController.navigate(Screen.Profile.createRoute("12345"))
```

---

## Bölüm 18: NavType Tanımlama

NavType, argument'lerin tipini belirler.

**Standart NavType'lar:**

```kotlin
NavType.StringType      // String
NavType.IntType         // Int
NavType.LongType        // Long
NavType.FloatType       // Float
NavType.BoolType        // Boolean
```

**Örnek - Farklı Tipler:**

```kotlin
composable(
    "user/{userId}/{isActive}",
    arguments = listOf(
        navArgument("userId") { type = NavType.IntType },
        navArgument("isActive") { type = NavType.BoolType }
    )
) { backStackEntry ->
    val userId = backStackEntry.arguments?.getInt("userId") ?: 0
    val isActive = backStackEntry.arguments?.getBoolean("isActive") ?: false
    UserScreen(userId = userId, isActive = isActive)
}

// Navigate
navController.navigate("user/123/true")
```

**Parcelable ve Serializable:**

```kotlin
// Parcelable için
navArgument("user") {
    type = NavType.ParcelableType<User>()
}

// Serializable için
navArgument("data") {
    type = NavType.SerializableType<MyData>()
}
```

**Önemli Not:** Parcelable/Serializable kullanımı önerilmez. Bunun yerine ID geçirip ViewModel'den veri çekmek daha iyidir.

---

## Bölüm 19: Optional Arguments (Opsiyonel Parametreler)

Bazı argument'ler opsiyonel olabilir.

**Query Parameter Stili:**

```kotlin
composable(
    "profile?userId={userId}",
    arguments = listOf(
        navArgument("userId") {
            type = NavType.StringType
            defaultValue = ""
            nullable = true
        }
    )
) { backStackEntry ->
    val userId = backStackEntry.arguments?.getString("userId")
    ProfileScreen(userId = userId)
}

// Navigate - userId ile
navController.navigate("profile?userId=123")

// Navigate - userId olmadan
navController.navigate("profile")
```

**Default Value ile:**

```kotlin
composable(
    "settings/{theme}",
    arguments = listOf(
        navArgument("theme") {
            type = NavType.StringType
            defaultValue = "light"
        }
    )
) { backStackEntry ->
    val theme = backStackEntry.arguments?.getString("theme") ?: "light"
    SettingsScreen(theme = theme)
}
```

**Nullable Arguments:**

```kotlin
navArgument("optionalParam") {
    type = NavType.StringType
    nullable = true
}

// Kullanım
val param = backStackEntry.arguments?.getString("optionalParam")
```

---

## Bölüm 20: Deep Link ile Navigation

Deep linking, uygulamanın dışından (URL, Intent) direkt bir ekrana yönlendirme yapmaktadır.

**Basit Deep Link:**

```kotlin
composable(
    "profile/{userId}",
    deepLinks = listOf(
        navDeepLink {
            uriPattern = "https://myapp.com/profile/{userId}"
        }
    )
) { backStackEntry ->
    val userId = backStackEntry.arguments?.getString("userId")
    ProfileScreen(userId = userId ?: "")
}
```

**AndroidManifest.xml'de Intent Filter:**

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data
            android:scheme="https"
            android:host="myapp.com" />
    </intent-filter>
</activity>
```

**Custom Scheme Deep Link:**

```kotlin
navDeepLink {
    uriPattern = "myapp://profile/{userId}"
}
```

**Intent ile Test:**

```kotlin
val intent = Intent(
    Intent.ACTION_VIEW,
    Uri.parse("https://myapp.com/profile/123")
)
startActivity(intent)
```

---

*Devam etmek için "devam" veya "sonraki bölüm" yazabilirsiniz.*

