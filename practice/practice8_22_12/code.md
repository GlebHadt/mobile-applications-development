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
    val nums = listOf(1, 2, 3, 4, 5, 6)

    // 1. map — преобразование каждого элемента
    println("map:")
    println(nums.map { it * it }) // [1, 4, 9, 16, 25, 36]

    // 2. filter — фильтрация элементов
    println("\nfilter:")
    println(nums.filter { it % 2 == 0 }) // [2, 4, 6]

    // 3. flatMap — объединение списков
    println("\nflatMap:")
    println(listOf(listOf(1, 2), listOf(3, 4)).flatMap { it })
    // [1, 2, 3, 4]

    // 4. forEach — перебор элементов
    println("\nforEach:")
    nums.forEach { print("$it ") }
    println()

    // 5. any / all / none — проверка условий
    println("\nany / all / none:")
    println(nums.any { it > 5 })   // true
    println(nums.all { it > 0 })   // true
    println(nums.none { it > 10 }) // true

    // 6. find / firstOrNull — поиск элемента
    println("\nfind / firstOrNull:")
    println(nums.find { it % 2 == 0 }) // 2
    println(nums.firstOrNull { it > 100 }) // null

    // 7. count — подсчёт элементов
    println("\ncount:")
    println(nums.count { it % 2 == 0 }) // 3

    // 8. reduce — накопление без начального значения
    println("\nreduce:")
    println(nums.reduce { acc, n -> acc + n }) // 21

    // 9. fold — накопление с начальным значением
    println("\nfold:")
    println(nums.fold(100) { acc, n -> acc + n }) // 121

    // 10. groupBy — группировка элементов
    println("\ngroupBy:")
    println(nums.groupBy { it % 2 })
    // {1=[1, 3, 5], 0=[2, 4, 6]}

    // 11. sortedBy — сортировка по длине строки
    println("\nsortedBy:")
    println(listOf("apple", "kiwi", "banana").sortedBy { it.length })
    // [kiwi, apple, banana]

    // 12. associate — создание Map
    println("\nassociate:")
    println(nums.associate { it to it * it })
    // {1=1, 2=4, 3=9, 4=16, 5=25, 6=36}

    // 13. takeWhile / dropWhile
    println("\ntakeWhile / dropWhile:")
    println(nums.takeWhile { it < 4 }) // [1, 2, 3]
    println(nums.dropWhile { it < 4 }) // [4, 5, 6]
}
```
![5](screenshots/task5-1.png)
![56](screenshots/task5-2.png)
![57](screenshots/task5-3.png)
![58](screenshots/task5-4.png)
![59](screenshots/task5-5.png)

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

