# code-template

# Практическая работа
## Тема: Kotlin: ООП
## Занятие 2. Интерфейсы, sealed-классы, делегирование, вложенные/внутренние классы, generics (обзорно)

### Задание 11. Интерфейсы Shape + Named · интерфейсы

```kotlin
interface Shape {

    fun area(): Double

    fun describe(): String = "Фигура: ${area()}"
}

interface Named {

    val name: String
}

class Circle(val radius: Double) : Shape, Named {

    override val name: String = "Круг"

    override fun area(): Double {
        return Math.PI * radius * radius
    }
}

fun main() {

    val circle = Circle(2.0)

    println("name = ${circle.name}")
    println("area = %.2f".format(circle.area()))
    println("describe = ${circle.describe()}")
}
```
![1](screenshots/task1.png)

### Задание 12. sealed class — статус заказа

```kotlin
sealed class OrderStatus {

    data class New(val createdAt: Long) : OrderStatus()

    data class Paid(val amount: Double) : OrderStatus()

    data class Shipped(val tracking: String) : OrderStatus()

    object Cancelled : OrderStatus()
}

fun describe(s: OrderStatus): String {

    return when (s) {
        is OrderStatus.New -> "Новый заказ"

        is OrderStatus.Paid -> "Оплачен на ${s.amount}"

        is OrderStatus.Shipped -> "Отправлен. Трек-номер: ${s.tracking}"

        OrderStatus.Cancelled -> "Отменён"
    }
}

fun main() {

    println(describe(OrderStatus.New(1700000000)))
    println(describe(OrderStatus.Paid(1500.0)))
    println(describe(OrderStatus.Shipped("RU123456789")))
    println(describe(OrderStatus.Cancelled))
}
```
![2](screenshots/task2.png)

### Задание 13. Конфликт default-методов · super<A> 

```kotlin
interface A {
    fun hello(): String {
        return "Привет из A"
    }
}

interface B {
    fun hello(): String {
        return "Привет из B"
    }
}

class C : A, B {

    override fun hello(): String {
        return super<A>.hello() + " + " + super<B>.hello()
    }
}

fun main() {
    println(C().hello())
}
```
![3](screenshots/task3.png)
