
# Практическая работа по Kotlin

---

## Задание 1. Функции-калькуляторы · базовые функции · easy

**Код программы:**

```kotlin
fun add(a: Int, b: Int): Int {
    return a + b
}

fun sub(a: Int, b: Int): Int {
    return a - b
}

fun mul(a: Int, b: Int): Int {
    return a * b
}

fun div(a: Int, b: Int): Int? {
    return if (b == 0) {
        null
    } else {
        a / b
    }
}

fun main() {
    println("Сложение: ${add(30, 5)}")
    println("Вычитание: ${sub(10, 4)}")
    println("Умножение: ${mul(6, 7)}")
    println("Деление: ${div(10, 2)}")
    println("Деление на ноль: ${div(10, 0)}")
}
```
**Скриншот кода**

![1](Код1.png)

**Скриншот выполнения**

![2](Результат1.png)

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

![3](задание2.png)
