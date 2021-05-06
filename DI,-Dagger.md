## DI란?
DI란?
어떠한 클래스의 의존성을 외부에서 주입받도록 코드를 작성하는 방식을 말합니다.
```kotlin
// CoffeeDripper에서 필요한 CoffeeBean, BoiledWater 안에서 만들어 사용 하는 방법
class CoffeeDripper {
    private val coffeeBean = CoffeeBean()
    private val boiledWater = BoiledWater()

    fun dripCoffee() {
        // do something
    }
}
```
```kotlin
// CoffeeDripper에서 필요한 CoffeeBean, BoiledWater 외부에서 생성시점에 주입받는 방법
class CoffeeDripper constructor(
    private val coffeeBean: CoffeeBean,
    private val boiledWater: BoiledWater
) {
    fun dripCoffee() {
        // do something
    }
}
```
위의 예시중에서 아래의 경우를 **DI(Dependency Injection)** 라고 부르며, 여러가지 구조적 장점이 있어 많이 사용됩니다.

## Dagger란?
```kotlin
// 의존성 관계가 복잡한 경우
fun main() {
    // CoffeeDripper는 CoffeeBean, BoiledWater을 의존하지만 CoffeeBean, BoiledWater도 각각 의존하는 것들이 존재하여 복잡해짐
    val coffeeDripper = CoffeeDripper(
        CoffeeBean(
            RawBean(),
            RoastingMachine()
        ),
        BoiledWater(
            Water(),
            ElectricHeater()
        )
    )
    coffeDripper.dripCoffee()
}
```
위의 예시처럼 직접 프로그래머가 만들어 넣어줄 수 있지만 의존성이 복잡해지면 많은 관용구(반복되는 코드들)이 생기게 되며, 이로 인해 실수하는 코드들이 많이 발생하게 됩니다.   
이런 반복되는 코드들을 프로그래머가 직접 작성하는 것이 아닌 **Dagger라는 framework를 통해 자동으로 생성**하여 쉽게 DI를 구현할 수 있습니다.

## 실제 작업하면서 Dagger를 건드려야 하는 부분들
Dagger는 초반 프로젝트 구조를 잡을때 한번 설정해두면 나중에는 크게 수정할 부분이 없습니다.   
대신 Activity(Fragment), ViewModel 만들때 정형화된 방법을 적용해서 만들어주면 됩니다.

### Activity(Fragment) 만들때
```kotlin
@AndroidEntryPoint
class MainActivity : BaseActivity<ActivityMainBinding>(R.layout.activity_main) {
    ...
}
```
위와 같이 액티비티 클래스 위에 @AndroidEntryPoint 적어주면 됩니다.

### ViewModel 만들때
```kotlin
@HiltViewModel
class MainViewModel @Inject constructor(
    private val serverTimeRepository: ServerTimeRepository,
    private val appSharedPreference: AppSharedPreference
) : BaseViewModel() {
    ....
}
```
위와 같이 뷰모델 클래스 위에 @HiltViewModel 적어주고, 생성자(constructor) @Inject 적어주면 됩니다.  
이때 뷰모델 내부에서 사용할 Repository를 생성자에 적어주면 Dagger가 알아서 채워줍니다.

### Activity(Fragment)에서 ViewModel 사용할때
```kotlin
@AndroidEntryPoint
class MainActivity : BaseActivity<ActivityMainBinding>(R.layout.activity_main) {
    private val viewModel by viewModelOf<MainViewModel>()
}
```
위와 같이 작성하면 viewModel 생성됩니다.