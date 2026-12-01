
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

### Задание 2. Чётные числа

```
fun main() {
    for (i in 1..20) {
        // Пропускаем нечётные числа
        if (i % 2 != 0) {
            continue
        }

        // Проверяем кратность 3 или 5
        if (i % 3 == 0 || i % 5 == 0) {
            println(i)
        }
    }
}
```

![3](задание2.png)
