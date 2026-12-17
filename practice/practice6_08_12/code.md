# Практическая работа
## Тема: Kotlin: ООП. Классы, свойства, конструкторы, наследование


### Задание 2. Класс BankAccount · инкапсуляция

```kotlin
class BankAccount(initial: Double) {

    private var balance: Double = initial

    fun deposit(amount: Double) {
        require(amount > 0) {
            "Сумма пополнения должна быть больше нуля"
        }
        balance += amount
    }

    fun withdraw(amount: Double) {
        require(amount > 0) {
            "Сумма снятия должна быть больше нуля"
        }

        if (amount > balance) {
            throw IllegalArgumentException("Недостаточно средств")
        }

        balance -= amount
    }

    fun getBalance(): Double {
        return balance
    }
}

fun main() {
    val acc = BankAccount(100.0)

    acc.deposit(50.0)
    println(acc.getBalance()) // 150.0

    try {
        acc.withdraw(200.0)
    } catch (e: IllegalArgumentException) {
        println(e.message)
    }

    println(acc.getBalance()) // 150.0
}
```
![2](screenshots/2.png)

### Задание 3.

```kotlin
open class Animal(val name: String) {

    open fun sound(): String {
        return "Неизвестный звук"
    }

    open val description: String
        get() = "Животное по имени $name"
}

class Dog(name: String) : Animal(name) {

    override fun sound(): String {
        return "Гав"
    }

    override val description: String
        get() = "Собака $name"
}

class Cat(name: String) : Animal(name) {

    override fun sound(): String {
        return "Мяу"
    }

    override val description: String
        get() = "Кот $name"
}

fun main() {

    val animals: List<Animal> = listOf(
        Dog("Рекс"),
        Dog("Бобик"),
        Cat("Мурка"),
        Cat("Барсик")
    )

    animals.forEach { animal ->
        println("${animal.name}: ${animal.sound()} — ${animal.description}")
    }
}
```
![3](screenshots/3.png)

### Задание 4.

```kotlin
abstract class Shape {

    abstract fun area(): Double
    abstract fun perimeter(): Double

    fun info(): String {
        return "${this::class.simpleName}: " +
                "area=%.2f, perim=%.2f".format(area(), perimeter())
    }
}

class Circle(val radius: Double) : Shape() {

    override fun area(): Double {
        return Math.PI * radius * radius
    }

    override fun perimeter(): Double {
        return 2 * Math.PI * radius
    }
}

class Square(val side: Double) : Shape() {

    override fun area(): Double {
        return side * side
    }

    override fun perimeter(): Double {
        return 4 * side
    }
}

class Triangle(val a: Double, val b: Double, val c: Double) : Shape() {

    override fun area(): Double {
        val s = (a + b + c) / 2
        return Math.sqrt(s * (s - a) * (s - b) * (s - c))
    }

    override fun perimeter(): Double {
        return a + b + c
    }
}

fun main() {

    val shapes: List<Shape> = listOf(
        Circle(2.0),
        Square(3.0),
        Triangle(3.0, 4.0, 5.0)
    )

    shapes.forEach {
        println(it.info())
    }
}
```
![4](screenshots/4.png)

### Задание 5. data class + copy · data-класс

```kotlin
data class Product(val id: Long, val name: String, val price: Double)

fun main() {
    val p1 = Product(1, "Кофе", 599.0)
    val p2 = Product(1, "Кофе", 599.0)
    val p3 = Product(2, "Чай", 299.0)

    println("p1 == p2 -> ${p1 == p2}") // true
    println("p1 == p3 -> ${p1 == p3}") // false

    val copied = p1.copy(price = 699.0)
    println("копия -> $copied")

    val (id, name, price) = p1
    println("unpack -> id=$id, name=$name, price=$price")
}
```

![5](screenshots/5.png)

### Задание 6. Синглтон + companion · object

```kotlin
object Settings {
    var theme: String = "light"
    var fontSize: Int = 14
}

class Formatter {
    companion object {
        fun describe(fontSize: Int): String = "шрифт $fontSize pt"
    }
}

fun main() {
    Settings.theme = "dark"
    println("theme = ${Settings.theme}")
    println(Formatter.describe(16))
}
```

![6](screenshots/6.png)

### Задание 7. Валидация в init · конструктор + init 

```kotlin
class Email(val value: String) {
    val domain: String

    init {
        require(value.isNotBlank()) { "Email не может быть пустым" }
        require(value.contains("@")) { "Email должен содержать символ @" }
        domain = value.substringAfter("@")
        require(domain.isNotBlank()) { "Домен после @ не может быть пустым" }
    }
}

fun main() {
    val validEmail = Email("anna@example.com")
    println("Домен: ${validEmail.domain}")

    try {
        Email("bad")
    } catch (e: IllegalArgumentException) {
        println("Ошибка валидации: ${e.message}")
    }
}
```

![7](screenshots/7.png)

### Задание 8. Полиморфизм: платежи · abstract + override

```kotlin
abstract class Payment {
    abstract val name: String
    abstract fun pay(amount: Double): String
}

class CardPayment(val cardNumber: String) : Payment() {
    override val name: String
        get() = "Карта **** ${cardNumber.takeLast(4)}"

    override fun pay(amount: Double): String = "списано $amount"
}

class CashPayment : Payment() {
    override val name: String = "Наличные"

    override fun pay(amount: Double): String = "получено $amount"
}

fun main() {
    val payments: List<Payment> = listOf(
        CardPayment("4276123456781234"),
        CashPayment()
    )

    payments.forEach { payment ->
        println("${payment.name}: ${payment.pay(100.0)}")
    }
}
```

![8](screenshots/8.png)

### Задание 9. Мини-программа: каталог товаров · всё вместе

```kotlin
data class Category(val id: Long, val title: String)

data class Product(
    val id: Long,
    val name: String,
    val price: Double,
    val category: Category?
)

class Catalog {
    private val products = mutableListOf<Product>()

    fun add(p: Product) {
        products.add(p)
    }

    fun count(): Int = products.size

    fun byCategory(category: Category): List<Product> {
        return products.filter { it.category == category }
    }

    fun averagePrice(): Double {
        if (products.isEmpty()) return 0.0
        return products.map { it.price }.average()
    }

    fun cheapest(): Product? {
        return products.minByOrNull { it.price }
    }
}

fun main() {
    val drinks = Category(1, "Напитки")
    val electronics = Category(2, "Электроника")

    val catalog = Catalog()
    catalog.add(Product(1, "Чай", 99.0, drinks))
    catalog.add(Product(2, "Кофе", 501.0, drinks))
    catalog.add(Product(3, "Наушники", 2400.0, electronics))
    catalog.add(Product(4, "Мышь", 2000.0, electronics))

    println("Всего товаров: ${catalog.count()}")
    println("В категории ${drinks.title}: ${catalog.byCategory(drinks).size}")
    println("Средняя цена: %.2f".format(catalog.averagePrice()))

    val cheapest = catalog.cheapest()
    if (cheapest != null) {
        println("Самый дешёвый: ${cheapest.name} (%.2f)".format(cheapest.price))
    }
}
```

![9](screenshots/9.png)

### Задание 10. Мини-программа: геометрическая коллекция · abstract + sealed

```kotlin
import kotlin.math.sqrt

sealed class Figure {
    abstract fun area(): Double
}

data class Circle(val radius: Double) : Figure() {
    override fun area(): Double = Math.PI * radius * radius
}

data class Rectangle(val w: Double, val h: Double) : Figure() {
    override fun area(): Double = w * h
}

data class Triangle(val a: Double, val b: Double, val c: Double) : Figure() {
    override fun area(): Double {
        val p = (a + b + c) / 2.0
        return sqrt(p * (p - a) * (p - b) * (p - c))
    }
}

class FigureCollection {
    private val figures = mutableListOf<Figure>()

    fun add(f: Figure) {
        figures.add(f)
    }

    fun count(): Int = figures.size

    fun totalArea(): Double = figures.sumOf { it.area() }

    fun largest(): Figure? = figures.maxByOrNull { it.area() }
}

fun main() {
    val collection = FigureCollection()
    collection.add(Circle(2.0))
    collection.add(Rectangle(3.0, 4.0))
    collection.add(Triangle(3.0, 4.0, 5.0))
    collection.add(Circle(5.0))
    collection.add(Rectangle(2.0, 2.0))

    println("Фигур: ${collection.count()}")
    println("Суммарная площадь: %.2f".format(collection.totalArea()))
    println("Самая большая: ${collection.largest()}")
}
```

![10](screenshots/10.png)
