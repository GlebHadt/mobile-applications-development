# Практическая работа
## Тема: Kotlin: Интерфейсы, sealed-классы, делегирование, вложенные/внутренние классы, generics (обзорно)

### Задание 14.

```kotlin
interface Logger {
    fun log(msg: String)
}

class ConsoleLogger : Logger {
    override fun log(msg: String) = println("[console] $msg")
}

class Service(logger: Logger) : Logger by logger {
    fun doWork() {
        log("начали работу")
    }
}

fun main() {
    val service = Service(ConsoleLogger())
    service.doWork()
}

```
![1](screenshots/task14.png)

### Задание 15.

```kotlin
import kotlin.properties.Delegates

class Profile {
    val id: Long by lazy {
        println("генерация id")
        42L
    }

    var nickname: String by Delegates.observable("гость") { _, old, new ->
        println("nickname: '$old' -> '$new'")
    }
}

fun main() {
    val profile = Profile()
    println(profile.id)
    println(profile.id)

    profile.nickname = "Анна"
    profile.nickname = "Аня"
}

```
![2](screenshots/task15.png)

### Задание 16.

```kotlin
class Outer(val x: Int) {
    class Nested {
        fun hello(): String = "Nested"
    }

    inner class Inner {
        fun getX(): Int = x
    }
}

fun main() {
    val nested = Outer.Nested()
    println(nested.hello())

    val outer = Outer(42)
    val inner = outer.Inner()
    println(inner.getX())
}

```
![3](screenshots/task16.png)

### Задание 17.

```kotlin
class Box<T>(var value: T) {
    fun get(): T = value
    fun set(v: T) {
        value = v
    }

    fun <R> map(f: (T) -> R): Box<R> = Box(f(value))
}

fun main() {
    val intBox = Box(5)
    val doubledBox = intBox.map { it * 2 }
    println(doubledBox.get())

    val strBox = Box("Kotlin")
    println(strBox.get())
}

```
![4](screenshots/task17.png)

### Задание 18.

```kotlin
data class OrderItem(val name: String, val price: Double, val qty: Int)

sealed class OrderStatus {
    data class New(val createdAt: Long) : OrderStatus()
    data class Paid(val amount: Double) : OrderStatus()
    data class Shipped(val tracking: String) : OrderStatus()
    object Cancelled : OrderStatus()
}

data class Order(val id: Long, val items: List<OrderItem>) {
    fun total(): Double = items.sumOf { it.price * it.qty }
}

interface OrderProcessor {
    fun process(order: Order): OrderStatus
}

class SimpleOrderProcessor : OrderProcessor {
    override fun process(order: Order): OrderStatus {
        val sum = order.total()
        return if (sum < 1000.0) {
            OrderStatus.New(System.currentTimeMillis())
        } else {
            OrderStatus.Paid(sum)
        }
    }
}

fun describe(s: OrderStatus): String = when (s) {
    is OrderStatus.New -> "Новый заказ"
    is OrderStatus.Paid -> "Оплачен на ${s.amount}"
    is OrderStatus.Shipped -> "Отправлен"
    OrderStatus.Cancelled -> "Отменён"
}

fun main() {
    val processor = SimpleOrderProcessor()

    val order1 = Order(1, listOf(OrderItem("Книга", 250.0, 2)))
    val order2 = Order(2, listOf(OrderItem("Клавиатура", 2500.0, 1)))

    println("Заказ ${order1.id}: ${order1.total()} → ${describe(processor.process(order1))}")
    println("Заказ ${order2.id}: ${order2.total()} → ${describe(processor.process(order2))}")
}

```
![5](screenshots/task18.png)

### Задание 19.

```kotlin
interface Formatter {
    fun format(text: String): String
}

class UpperFormatter : Formatter {
    override fun format(text: String): String = text.uppercase()
}

class PrefixFormatter(val prefix: String) : Formatter {
    override fun format(text: String): String = "$prefix$text"
}

class Pipeline(formatter: Formatter) : Formatter by formatter {
    fun run(text: String): String = format(text)
}

fun main() {
    val upperPipeline = Pipeline(UpperFormatter())
    val prefixPipeline = Pipeline(PrefixFormatter(">> "))

    println("UpperFormatter → ${upperPipeline.run("hello")}")
    println("PrefixFormatter(\">> \") → ${prefixPipeline.run("hello")}")
}

```

![6](screenshots/task19.png)

### Задание 20.

```kotlin
sealed class LibraryItem {
    abstract val title: String
}

data class Book(
    override val title: String,
    val author: String,
    val pages: Int
) : LibraryItem()

data class Magazine(
    override val title: String,
    val issue: Int
) : LibraryItem()

abstract class Person(val name: String) {
    abstract fun role(): String
}

class Reader(name: String) : Person(name) {
    override fun role() = "Читатель"
}

class Librarian(name: String) : Person(name) {
    override fun role() = "Библиотекарь"
}

class Library {
    private val items = mutableListOf<LibraryItem>()

    fun add(item: LibraryItem) {
        items.add(item)
    }

    fun count(): Int = items.size

    fun titles(): List<String> = items.map { it.title }

    fun find(predicate: (LibraryItem) -> Boolean): List<LibraryItem> = items.filter(predicate)
}

fun main() {
    val library = Library()
    library.add(Book("Мастер и Маргарита", "М. Булгаков", 480))
    library.add(Book("Война и мир", "Л. Толстой", 1225))
    library.add(Magazine("Хакер", 290))
    library.add(Book("1984", "Дж. Оруэлл", 320))
    library.add(Magazine("Наука и жизнь", 5))

    println("Всего: ${library.count()}")
    println("Названия: ${library.titles()}")

    val booksOnly = library.find { it is Book }
    println("Найдено книг: ${booksOnly.size}")

    val staff: List<Person> = listOf(Reader("Иван"), Librarian("Елена"))
    staff.forEach { println("${it.name} — ${it.role()}") }
}

```

![7](screenshots/task20.png)

