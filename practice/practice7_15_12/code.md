# code-template

# Практическая работа
## Тема: Kotlin: ООП
## Занятие 2. Интерфейсы, sealed-классы, делегирование, вложенные/внутренние классы, generics (обзорно)

### Задание 11.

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

### Задание 12.

```kotlin

```
![2](screenshots/task2.png)

### Задание 13.

```kotlin

```
![3](screenshots/task3.png)
