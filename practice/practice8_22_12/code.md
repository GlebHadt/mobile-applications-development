# Практическая работа
## Тема: Kotlin: Лямбда-выражения

### Задание 1. Базовая лямбда

```kotlin
val isPositive: (Int) -> Boolean = { it > 0 }

fun main() {
    println(isPositive(5))   // true
    println(isPositive(0))   // false
    println(isPositive(-3))  // false
}
```
![1](screenshots/task1.png)

### Задание 2. Своя функция высшего порядка

```kotlin
fun applyTwice(x: Int, f: (Int) -> Int): Int {
    return f(f(x))
}

fun main() {
    println(applyTwice(3) { it * 2 })  // 12
    println(applyTwice(5) { it + 1 })  // 7
}
```
![2](screenshots/task2.png)

### Задание 3. Замыкание-счётчик

```kotlin
fun makeAccumulator(start: Int): (Int) -> Int {
    var sum = start

    return { value ->
        sum += value
        sum
    }
}

fun main() {
    val acc = makeAccumulator(10)

    println(acc(5))   // 15
    println(acc(3))   // 18
    println(acc(10))  // 28
}
```
![3](screenshots/task3.png)

### Задание 4. Лямбда с получателем

```kotlin
class Person {
    var name: String = ""
    var age: Int = 0

    override fun toString() = "Person(name=$name, age=$age)"
}

fun configurePerson(block: Person.() -> Unit): Person {
    val person = Person()
    person.block()
    return person
}

fun main() {
    val p = configurePerson {
        name = "Ivan"
        age = 25
    }

    println(p) // Person(name=Ivan, age=25)
}
```
![4](screenshots/task4.png)

### Задание 5.

```kotlin
fun main() {
    val nums = listOf(3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5)

    val result = nums
        .filter { it % 2 == 0 }  // Оставляем чётные
        .map { it * it }         // Возводим в квадрат
        .sortedDescending()      // Сортируем по убыванию
        .take(3)                 // Берём первые 3 элемента

    println(result) // [64, 36, 16]
}
```
![5](screenshots/task5.png)

### Задание 6.

```kotlin

```

![6](screenshots/task6.png)

### Задание 7.

```kotlin

```

![7](screenshots/task7.png)

### Задание 8.

```kotlin

```

![8](screenshots/task8.png)

