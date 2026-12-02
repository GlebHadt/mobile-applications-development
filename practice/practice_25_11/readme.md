# Практическая работа
## Тема: Kotlin: Условные конструкции

### Задание 1.

```kotlin
fun main() {
    print("Баллы (0..100): ")

    val score = readLine()?.toIntOrNull()

    if (score == null || score !in 0..100) {
        println("Ошибка: нужно целое число от 0 до 100")
        return
    }

    val grade = when (score) {
        in 90..100 -> "A (отлично)"
        in 80..89 -> "B (хорошо)"
        in 70..79 -> "C (удовлетворительно)"
        in 60..69 -> "D (слабо)"
        in 0..59 -> "F (не сдано)"
        else -> "Ошибка: нужно целое число от 0 до 100"
    }

    println("Оценка: $grade")
}
```
![1](screenshots/task1.png)

### Задание 2.

```kotlin
fun main() {
    print("Первое число: ")
    val a = readln().toDoubleOrNull()

    print("Операция (+ - * /): ")
    val op = readln()

    print("Второе число: ")
    val b = readln().toDoubleOrNull()

    if (a == null || b == null) {
        println("Ошибка: нужно ввести числа")
        return
    }

    val result = when (op) {
        "+" -> (a + b).toString()
        "-" -> (a - b).toString()
        "*" -> (a * b).toString()
        "/" -> {
            if (b == 0.0) {
                "Ошибка: деление на 0"
            } else {
                "%.2f".format(a / b)
            }
        }
        else -> "Неизвестная операция: '$op'"
    }

    if (result.startsWith("Ошибка") || result.startsWith("Неизвестная")) {
        println(result)
    } else {
        println("Результат: %.2f".format(result.toDouble()))
    }
}
```
![2](screenshots/task2.png)

### Задание 3.

```kotlin
fun season(month: Int, day: Int): String {

    // Проверка корректности даты
    if (month !in 1..12 || day !in 1..31) {
        return "некорректная дата"
    }

    return when {
        (month == 3 && day >= 21) ||
        month in 4..5 ||
        (month == 6 && day <= 20) -> "весна"

        (month == 6 && day >= 21) ||
        month in 7..8 ||
        (month == 9 && day <= 22) -> "лето"

        (month == 9 && day >= 23) ||
        month in 10..11 ||
        (month == 12 && day <= 20) -> "осень"

        else -> "зима"
    }
}

fun main() {
    println(season(4, 10))  // весна
    println(season(7, 15))  // лето
    println(season(10, 5))  // осень
    println(season(1, 15))  // зима
    println(season(12, 25)) // зима
    println(season(13, 1))  // некорректная дата
}
```
![3](screenshots/task3.png)

### Задание 4.

```kotlin
fun classifyTriangle(a: Double, b: Double, c: Double): String {
    val eps = 1e-9

    // Проверка положительности сторон
    if (a <= 0 || b <= 0 || c <= 0) {
        return "не треугольник"
    }

    // Проверка неравенства треугольника
    if (a + b <= c || a + c <= b || b + c <= a) {
        return "не треугольник"
    }

    // Сравнение сторон с учётом погрешности
    val ab = kotlin.math.abs(a - b) < eps
    val ac = kotlin.math.abs(a - c) < eps
    val bc = kotlin.math.abs(b - c) < eps

    return when {
        ab && ac -> "равносторонний"
        ab || ac || bc -> "равнобедренный"
        else -> "разносторонний"
    }
}

fun main() {
    println(classifyTriangle(3.0, 3.0, 3.0))
    println(classifyTriangle(3.0, 4.0, 5.0))
    println(classifyTriangle(1.0, 2.0, 10.0))
    println(classifyTriangle(5.0, 5.0, 8.0))
    println(classifyTriangle(-1.0, 2.0, 3.0))
}
```
![4](screenshots/task4.png)

### Задание 5.

```kotlin
fun ageCategory(age: Int): String {
    return when (age) {
        in 0..2 -> "младенец"
        in 3..11 -> "ребёнок"
        in 12..17 -> "подросток"
        in 18..64 -> "взрослый"
        in 65..130 -> "пожилой"
        else -> "некорректный возраст"
    }
}

fun main() {
    println(ageCategory(-1))  // некорректный возраст
    println(ageCategory(7))   // ребёнок
    println(ageCategory(30))  // взрослый
    println(ageCategory(70))  // пожилой
    println(ageCategory(200)) // некорректный возраст
}
```
![5](screenshots/task5.png)

### Задание 6.

```kotlin
fun dayName(n: Int): String? {
    return when (n) {
        1 -> "Понедельник"
        2 -> "Вторник"
        3 -> "Среда"
        4 -> "Четверг"
        5 -> "Пятница"
        6 -> "Суббота"
        7 -> "Воскресенье"
        else -> null
    }
}

fun main() {
    print("Введите номер дня недели (1..7): ")

    val n = readln().toIntOrNull()

    val result = n?.let { dayName(it) } ?: "некорректный номер"

    println(result)
}
```

![6](screenshots/task6.png)

### Задание 7.

```kotlin
fun finalPrice(total: Double, isVip: Boolean): Double {
    // Базовая скидка
    val base = when {
        total >= 10_000 -> 15
        total >= 5_000 -> 10
        total >= 1_000 -> 5
        else -> 0
    }

    // Дополнительная скидка для VIP
    val vipBonus = if (isVip) 5 else 0

    // Общая скидка не более 30%
    val discount = (base + vipBonus).coerceAtMost(30)

    // Расчёт итоговой цены
    return total * (100 - discount) / 100.0
}

fun main() {
    println("%.2f".format(finalPrice(800.0, false)))
    println("%.2f".format(finalPrice(800.0, true)))
    println("%.2f".format(finalPrice(5_500.0, false)))
    println("%.2f".format(finalPrice(15_000.0, true)))
}
```

![7](screenshots/task7.png)
