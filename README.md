**Kotlin interview questions
**

🔹 **What Are Coroutine Builders in Kotlin?**

Coroutine Builders are special Kotlin functions used to start coroutines.

Each builder defines how and when a coroutine runs, whether it returns a result, and how it's structured.

---

🔹 Main Coroutine Builders

1. launch
2. async
3. runBlocking
4. 4. withContext
---

🔸 1. launch

✅ Purpose:

Starts a new coroutine that runs without returning a result (fire-and-forget).

🔹 Syntax:

GlobalScope.launch {
    // background work
}

🔹 Returns:

A Job, which you can use to cancel or track the coroutine.

🔹 Use Case:

Use for tasks like updating UI, saving data to DB, sending logs, etc.


---

🔸 2. async

✅ Purpose:

Starts a coroutine that returns a result using a Deferred<T> (like a future or promise).

🔹 Syntax:

val result = async {
    // some computation
    return@async 10
}
val value = result.await()

🔹 Returns:

A Deferred<T> object — you call await() to get the result.

🔹 Use Case:

Parallel API calls, background calculations where you need the result.


---

🔸 3. runBlocking

✅ Purpose:

Starts a coroutine and blocks the current thread until it finishes.
⚠️ Only recommended for main functions or tests, not in Android UI.

🔹 Syntax:

fun main() = runBlocking {
    println("Start")
    delay(1000)
    println("End")
}

🔹 Use Case:

Unit testing coroutines

Running coroutines in main() function



---

🔸 4. withContext

✅ Purpose:

Switches the coroutine to a different dispatcher (thread context) and returns result.

🔹 Syntax:

val result = withContext(Dispatchers.IO) {
    // run on IO thread
    fetchDataFromDB()
}

🔹 Returns:

The result of the lambda block (like a regular function).

🔹 Use Case:

Switch from main thread to IO for DB/network, then back to main thread for UI update


Hilt vs. Koin comparison from Mohit Dubey’s article:


---

🚀 1. Setup & Configuration

Hilt

Built on Dagger, so setup is moderate to complex.

Requires annotations like @HiltAndroidApp, @Inject, @AndroidEntryPoint.

Tight lifecycle integration via @HiltAndroidApp  .


Koin

Lightweight and easy to start.

No code generation or annotations—just add dependencies and define modules.

Ideal for quick setups  .



---

🧠 2. DI Type & Performance

Hilt (compile-time DI)

Uses code generation during compilation; errors caught early.

Runtime is faster, but build times increase  .


Koin (runtime DI)

Resolves dependencies at runtime—simpler but adds a “slightly slower” startup cost.

Usually negligible, but may matter for large apps  .



---

✨ 3. Ease of Use & Learning Curve

Hilt has a steep learning curve—Dagger-based with complex concepts like scopes and components  .

Koin is beginner-friendly—Kotlin DSL, no boilerplate—easy for newcomers  .



---

📈 4. Scalability & Ecosystem

Hilt is ideal for large or enterprise apps—supports scoped components, subcomponents, integrates seamlessly with Android Jetpack  .

Koin works well for small‑to‑medium apps—scales, but lacks compile‑time guarantees and has loose scoping  .



---

🛠 5. Community & Support

Hilt: Official Google support, Jetpack-aligned, strong community  .

Koin: Community-driven, Kotlin-first, growing support though not backed by Google  .



---

✅ 6. When to Use What

Framework	Best For

Hilt	Large, complex projects; need compile‑time safety & Jetpack integration
Koin	Small‑to‑mid projects, prototypes; favor simplicity & fast setup



---

🎯 Quick Start Guide

Hilt Setup

@HiltAndroidApp
class MyApp : Application()

@Module @InstallIn(SingletonComponent::class)
object MyModule {
  @Provides fun provideRepo() = MyRepository()
}

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
  private val vm: MyViewModel by viewModels()
}

Koin Setup

val appModule = module {
  single { MyRepository() }
  factory { MyViewModel(get()) }
}

class MyApp : Application() {
  override fun onCreate() {
    super.onCreate()
    startKoin {
      androidContext(this@MyApp)
      modules(appModule)
    }
  }
}

class MainActivity : AppCompatActivity() {
  private val vm by viewModel<MyViewModel>()
}


---


Hilt: Compile-time speed, safety, Jetpack support, but complex.
Koin: Lightweight, fast to adopt, Kotlin-friendly, less boilerplate—but runtime dependent.
Use Hilt for larger, long-term apps and Koin for smaller projects or fast prototypes.

