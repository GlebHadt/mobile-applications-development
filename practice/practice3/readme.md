# Практическая работа
## Тема: Kotlin: функции и циклы

### Задание 1. Функции-калькуляторы · базовые функции

```kotlin
fun main() {
    val nums = intArrayOf(10, 20, 30, 40, 50)

    println("size = ${nums.size}")
    println("first = ${nums[0]}, last = ${nums[nums.lastIndex]}")
    println(nums.contentToString())
}
```
![1](screenshots/task1.png)

### Задание 2. Чётные числа · for + continue

```kotlin
fun main() {
    for (i in 1..20) {
        // Пропустить нечётные числа
        if (i % 2 != 0) continue

        // Проверить кратность 3 или 5
        if (i % 3 == 0 || i % 5 == 0) {
            print("$i ")
        }
    }
}
```
![2](screenshots/task2.png)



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
    println(digitSum(12345)) // 15
    println(digitSum(-9001)) // 10
    println(digitSum(0))     // 0
}
```
![1](screenshots/task3.png)

### Задание 4. Простое число · while + break/ранний return

```kotlin
fun isPrime(n: Int): Boolean {
    if (n < 2) return false

    var d = 2

    while (d * d <= n) {
        if (n % d == 0) {
            return false
        }
        d++
    }

    return true
}

fun main() {
    val numbers = listOf(1, 2, 17, 18, 97)

    for (n in numbers) {
        println("$n -> ${isPrime(n)}")
    }
}
```

![4](screenshots/task4.png)

### Задание 5. Аргументы по умолчанию и именованные · функции

```kotlin
fun formatPrice(
    value: Double,
    currency: String = "₽",
    decimals: Int = 2
): String {
    return "%.${decimals}f %s".format(value, currency)
}

fun main() {
    println(formatPrice(1999.0))
    println(formatPrice(1999.0, "$"))
    println(formatPrice(1999.0, decimals = 0))
    println(formatPrice(1999.0, currency = "€", decimals = 1))
}
```

![5](screenshots/task5.png)

### Задание 6. Vararg-сумма · vararg

```kotlin
fun sumAll(vararg nums: Int): Int {
    var total = 0

    for (n in nums) {
        total += n
    }

    return total
}

fun main() {
    println(sumAll())
    println(sumAll(5))
    println(sumAll(1, 2, 3, 4, 5))
    println(sumAll(*intArrayOf(10, 20, 30)))
}
```

![6](screenshots/task6.png)

### Задание 7. Метки · вложенные циклы

```kotlin
fun main() {
    outer@ for (i in 1..5) {
        for (j in 1..5) {
            if (i * j == 6) {
                println("Найдено: i=$i, j=$j")
                break@outer
            }
        }
    }
}
```
![7](screenshots/task7.png)

### Задание 8. Несколько возвращаемых значений · Pair + деструктуризация

```kotlin
fun minMax(a: Int, b: Int): Pair<Int, Int> {
    return if (a < b) {
        a to b
    } else {
        b to a
    }
}

fun main() {
    val (min, max) = minMax(7, 3)
    println("min = $min, max = $max")

    val (min2, max2) = minMax(5, 5)
    println("min = $min2, max = $max2")

    val (min3, max3) = minMax(10, 20)
    println("min = $min3, max = $max3")
}
```

![8](screenshots/task8.png)
