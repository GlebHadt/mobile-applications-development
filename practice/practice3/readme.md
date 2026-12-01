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

### Задание 2. Чётные числа · for + continue

```kotlin
fun main() {
    for (i in 1..20) {

        // Пропускаем нечётные числа
        if (i % 2 != 0) {
            continue
        }

        // Проверяем, кратно ли число 3 или 5
        if (i % 3 == 0 || i % 5 == 0) {
            print("$i ")
        }
    }
}
```
![Задание 2](screenshots/Массив2.png)

### Задание 3. Сумма цифр · while

```kotlin
fun digitSum(n: Int): Int {
    var x = Math.abs(n)
    var sum = 0

    while (x > 0) {
        sum += x % 10
        x /= 10
    }

    return sum
}

fun main() {
    println(digitSum(12345))
    println(digitSum(-9001))
    println(digitSum(0))
}
```

![3](screenshots/Массив3.png)
