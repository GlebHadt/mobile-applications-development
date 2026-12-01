# Практическая работа
## Тема: Kotlin: массивы

### Задание 1. Создать и напечатать массив · создание + contentToString

```kotlin
fun main() {
    val nums = intArrayOf(10, 20, 30, 40, 50)

    println("size = ${nums.size}")
    println("first = ${nums[0]}, last = ${nums[nums.lastIndex]}")
    println(nums.contentToString())
}
```
![Задание 1](screenshots/Массив1.png)

