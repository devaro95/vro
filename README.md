![VRO](https://github.com/devaro95/vro/blob/master/header.jpg)

[![Maven Central](https://img.shields.io/maven-central/v/io.github.devaro95.vro/vro-core?color=blue&style=flat-square&logo=apachemaven)](https://central.sonatype.com/namespace/io.github.devaro95.vro)

> [!NOTE]
> VRO is based on [EMA](https://github.com/carmabs/ema), an Android MVI architecture developed by [carmabs](https://github.com/carmabs).

# 👨‍💻 VRO

VRO is an Android architecture framework for **Jetpack Compose**. It follows **MVI driven by states**: every screen has one immutable `State`, the UI sends `Events` to a `ViewModel`, the ViewModel produces a new `State` (or a navigation, a dialog, an error…) and the UI renders it. It keeps a **clean architecture** split between what a screen shows (State), what the user does (Events), where it can go (Navigator + Destinations), the logic (ViewModel) and how it looks (Template / Screen).

What you get out of the box:

- A single-Activity Compose app with navigation, top bar, bottom bar, snackbar and bottom sheets already wired.
- Lifecycle callbacks in the ViewModel (`onStarter`, `onStart`, `onResume`, `onPause`) and survival across configuration changes.
- Typed navigation with destinations, **starters** (parameters for the next screen) and **back results**.
- Dialogs, errors, one-time events and skeleton (loading) states driven from the ViewModel.
- Koin integration and a `VROViewModelTest` base class for unit tests.

```
 ┌─────────────┐  event(E)   ┌──────────────┐ navigate(D) ┌─────────────┐
 │  Template / │ ──────────▶ │  ViewModel   │ ──────────▶ │  Navigator  │──▶ next screen
 │   Screen    │ ◀────────── │ (S, D, E)    │             └─────────────┘
 └─────────────┘  state S    └──────────────┘
                  (updateScreen / updateDialog / updateError / updateOneTime)
```

# 📦 Installation

VRO is published on **Maven Central** under the group `io.github.devaro95.vro`. Current version: **2.3.0**.

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

```toml
# gradle/libs.versions.toml
[versions]
vro = "2.3.0"
koin = "4.2.1"

[libraries]
vro-core = { group = "io.github.devaro95.vro", name = "vro-core", version.ref = "vro" }
vro-compose = { group = "io.github.devaro95.vro", name = "vro-compose", version.ref = "vro" }
koin-android = { group = "io.insert-koin", name = "koin-android", version.ref = "koin" }
```

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(libs.vro.core)     // States, events, destinations, ViewModels (Kotlin Multiplatform)
    implementation(libs.vro.compose)  // Activity, templates, screens, navigation (Android + Compose)
    implementation(libs.koin.android) // to call androidContext() in startKoin
}
```

Without a version catalog: `implementation("io.github.devaro95.vro:vro-compose:2.3.0")` and `implementation("io.github.devaro95.vro:vro-core:2.3.0")`.

VRO 2.3.0 is built with Kotlin 2.3.20, Koin 4.2.1, Navigation Compose 2.9.7, Material 3, `compileSdk` 36 and Java 21.

# 🚀 A screen in one minute

Each screen is made of a few small classes. With the recommended **Template** approach:

```kotlin
// State: everything the screen shows
data class HomeState(val text: String) : VROState {
    companion object { val INITIAL = HomeState(text = "") }
}

// Events: everything the user can do
sealed class HomeEvents : VROEvent {
    data object ButtonClick : HomeEvents()
}

// Destinations + Navigator: where the screen can go
sealed class HomeDestinations : VRODestination() {
    data class Detail(val id: String) : HomeDestinations()
}

class HomeNavigator(activity: VROComposableActivity, navController: NavController) :
    VROComposableNavigator<HomeDestinations>(activity, navController) {
    override fun onDestination(destination: HomeDestinations) {
        when (destination) {
            is HomeDestinations.Detail -> navigate(DetailTemplate::class, starter = DetailStarter(destination.id))
        }
    }
}

// ViewModel: the logic
class HomeViewModel : VROViewModel<HomeState, HomeDestinations, HomeEvents>() {
    override val initialState = HomeState.INITIAL

    override fun onEvent(event: HomeEvents) {
        when (event) {
            HomeEvents.ButtonClick -> updateScreen { copy(text = "Clicked!") }
        }
    }
}

// Mapper: texts, colors and icons
interface HomeTemplateMapper : VROTemplateMapper {
    fun title(): String
}

class HomeTemplateMapperImpl : HomeTemplateMapper {
    override fun title() = "Home"
}

// Render: the composables, fed by state + mapper
class HomeTemplateRender(
    override val state: HomeState,
    override val events: VROEventLauncher<HomeEvents>,
    val mapper: HomeTemplateMapper,
) : VROTemplateRender<HomeEvents, HomeState> {
    @Composable
    fun GetScreen() {
        Column {
            Text(text = mapper.title())
            Button(onClick = { event(HomeEvents.ButtonClick) }) { Text(text = state.text) }
        }
    }
}

// Template + TemplateContent: glue
class HomeTemplate(
    override val templateContent: VROTemplateContent<HomeState, HomeEvents, HomeTemplateMapper, HomeTemplateRender> =
        HomeTemplateContent(),
) : VROTemplate<HomeState, HomeEvents, HomeTemplateMapper, HomeTemplateRender>()

class HomeTemplateContent : VROTemplateContent<HomeState, HomeEvents, HomeTemplateMapper, HomeTemplateRender>() {
    override val mapper: HomeTemplateMapper by injectMapper()
    override fun render(state: HomeState) = HomeTemplateRender(state, events, mapper)

    @Composable
    override fun Content(state: HomeState) = render(state).GetScreen()

    @Composable
    override fun ScreenPreview() = Unit
}
```

Register it in Koin and in the Activity:

```kotlin
val presentationModule = module {
    factoryOf(::HomeViewModel)
    scope<HomeTemplateContent> {
        scopedOf(::HomeTemplateMapperImpl) bind HomeTemplateMapper::class
    }
}

class MainActivity : VROComposableActivity() {
    override val startScreen = HomeTemplate::class

    override fun NavGraphBuilder.createComposableContent(navController: NavHostController) {
        vroComposableTemplate(
            viewModel = { injectViewModel<HomeViewModel>() },
            navigator = HomeNavigator(this@MainActivity, navController),
            content = HomeTemplate::class,
        )
    }
}
```

The full walkthrough (Application, Koin, starters, top bar, dialogs…) is in the [Step-by-step guide](https://github.com/devaro95/vro/wiki/Step-by-step-guide).

# 📚 Documentation

The [VRO Wiki](https://github.com/devaro95/vro/wiki) covers everything:

| Page | What's in it |
| --- | --- |
| [Installation](https://github.com/devaro95/vro/wiki/Installation) | Dependencies, modules and Koin setup |
| [Core concepts](https://github.com/devaro95/vro/wiki/Core-concepts) | MVI with states, data flow, Template vs Screen |
| [Step-by-step guide](https://github.com/devaro95/vro/wiki/Step-by-step-guide) | Building a complete screen from scratch |
| [Navigation](https://github.com/devaro95/vro/wiki/Navigation) | Destinations, navigator, starters, back results |
| [Lifecycle and events](https://github.com/devaro95/vro/wiki/Lifecycle-and-events) | ViewModel callbacks and what the ViewModel can emit |
| [Dialogs and bottom sheets](https://github.com/devaro95/vro/wiki/Dialogs-and-bottom-sheets) | Dialog handler, dialogs with ViewModel, bottom sheets |
| [Customization](https://github.com/devaro95/vro/wiki/Customization) | Theme, top bar, bottom bar, snackbar, skeleton, tablet |
| [Components reference](https://github.com/devaro95/vro/wiki/Components-reference) | Every public class and its API |
| [Testing](https://github.com/devaro95/vro/wiki/Testing) | `VROViewModelTest` |
| [FAQ](https://github.com/devaro95/vro/wiki/FAQ) | Common pitfalls |

The [`sampleapp`](sampleapp) module is a runnable example of every feature.
