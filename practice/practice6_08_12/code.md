# code-template

# Практическая работа
## Тема: Kotlin: ООП. Классы, свойства, конструкторы, наследование


### Задание 2.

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
