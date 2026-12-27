# Практическая работа
## Тема: Kotlin: Generics и коллекции — полное руководство с практикой

### Задание 1. Обобщённый класс Pair

```kotlin
class Pair<A, B>(val first: A, val second: B) {
    fun swap(): Pair<B, A> {
        return Pair(second, first)
    }
}

fun main() {
    val p = Pair("hello", 42)
    println(p.first)  // hello
    println(p.second) // 42

    val swapped = p.swap()
    println(swapped.first)  // 42
    println(swapped.second) // hello
}

```
![1](task1.png)

### Задание 2. Ограничение типа и сортировка

```kotlin
fun <T : Comparable<T>> sortedDescending(list: List<T>): List<T> {
    val result = mutableListOf<T>()
    for (item in list) {
        result.add(item)
    }

    for (i in 0 until result.size) {
        for (j in i + 1 until result.size) {
            if (result[j] > result[i]) {
                val temp = result[i]
                result[i] = result[j]
                result[j] = temp
            }
        }
    }
    return result
}

fun main() {
    println(sortedDescending(listOf(3, 1, 4, 1, 5))) // [5, 4, 3, 1, 1]
    println(sortedDescending(listOf("b", "a", "c"))) // [c, b, a]
}

```
![2](task2.png)

### Задание 3. Ковариантность и out

```kotlin
class Repository<out T>(private val items: List<T>) {
    fun getAll(): List<T> = items
}

fun main() {
    val stringRepo = Repository(listOf("a", "b"))
    val anyRepo: Repository<Any> = stringRepo
    println(anyRepo.getAll()) // [a, b]
}

```
![3](task3.png)

### Задание 4. Reified: фильтрация по типу

```kotlin
inline fun <reified T> filterByType(list: List<Any>): List<T> {
    val result = mutableListOf<T>()
    for (item in list) {
        if (item is T) {
            result.add(item)
        }
    }
    return result
}

fun main() {
    val mixed = listOf(1, "hello", 2.5, "world", 3)
    val strings = filterByType<String>(mixed)
    println(strings) // [hello, world]
    val ints = filterByType<Int>(mixed)
    println(ints) // [1, 3]
}

```
![4](task4.png)
