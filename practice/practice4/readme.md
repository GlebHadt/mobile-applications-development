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
![1](screenshots/task1.png)

### Задание 2. Сумма и среднее · перебор + sum/average

```kotlin
fun main() {
    val nums = intArrayOf(4, 8, 15, 16, 23, 42)


    val sumBuiltin = nums.sum()
    val avgBuiltin = nums.average()

    println("sum (builtin) = $sumBuiltin")
    println("avg (builtin) = $avgBuiltin")


    var total = 0

    for (x in nums) {
        total += x
    }

    val avgManual = total.toDouble() / nums.size

    println("sum (manual)  = $total")
    println("avg (manual)  = $avgManual")
}
```
![2](screenshots/task2.png)

### Задание 3. Минимум и максимум · перебор

```kotlin
fun minOfArray(nums: IntArray): Int {
    require(nums.isNotEmpty()) { "Массив пустой!" }

    var min = nums[0]

    for (x in nums) {
        if (x < min) {
            min = x
        }
    }

    return min
}

fun maxOfArray(nums: IntArray): Int {
    require(nums.isNotEmpty()) { "Массив пустой!" }

    var max = nums[0]

    for (x in nums) {
        if (x > max) {
            max = x
        }
    }

    return max
}

fun main() {
    val nums = intArrayOf(3, 1, 4, 1, 5)
    val nums2 = intArrayOf(10, 20, 5, 30, 2)

    println("Первый массив: ${nums.contentToString()}")
    println("min = ${minOfArray(nums)}")
    println("max = ${maxOfArray(nums)}")

    println("Второй массив: ${nums2.contentToString()}")
    println("min = ${minOfArray(nums2)}")
    println("max = ${maxOfArray(nums2)}")

    // Сравнение со встроенными функциями
    println("Встроенный min = ${nums.minOrNull()}")
    println("Встроенный max = ${nums.maxOrNull()}")
}
```
![3](screenshots/task3.png)

### Задание 4. Реверс массива на месте · два указателя

```kotlin
fun reverseInPlace(nums: IntArray) {
    var left = 0
    var right = nums.lastIndex

    while (left < right) {

        val temp = nums[left]
        nums[left] = nums[right]
        nums[right] = temp


        left++
        right--
    }
}

fun main() {
    val nums = intArrayOf(1, 2, 3, 4, 5)

    println("До:    ${nums.contentToString()}")

    reverseInPlace(nums)

    println("После: ${nums.contentToString()}")
}
```
![4](screenshots/task4.png)

### Задание 5. Чётные → в новый массив · filter + toIntArray

```kotlin
fun evenManual(nums: IntArray): IntArray {
    var count = 0

    for (x in nums) {
        if (x % 2 == 0) {
            count++
        }
    }

    val result = IntArray(count)
    var index = 0

    for (x in nums) {
        if (x % 2 == 0) {
            result[index] = x
            index++
        }
    }

    return result
}

fun main() {
    val nums = intArrayOf(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)

    val evenFilter = nums.filter { it % 2 == 0 }.toIntArray()

    val evenManual = evenManual(nums)

    println("filter: ${evenFilter.contentToString()}")
    println("manual: ${evenManual.contentToString()}")
}
```
![5](screenshots/task5.png)

### Задание 6. Поиск и -1 · indexOf / ручной поиск

```kotlin
fun indexOf(nums: IntArray, target: Int): Int {
    for (i in nums.indices) {
        if (nums[i] == target) {
            return i
        }
    }

    return -1
}

fun main() {
    val nums = intArrayOf(10, 20, 30)

    println("Ручной поиск: ${indexOf(nums, 20)}")
    println("Встроенный: ${nums.indexOf(20)}")

    println("Ручной поиск: ${indexOf(nums, 99)}")
    println("Встроенный: ${nums.indexOf(99)}")

    val empty = intArrayOf()

    println("Ручной поиск: ${indexOf(empty, 5)}")
    println("Встроенный: ${empty.indexOf(5)}")

    val nums2 = intArrayOf(5, 10, 5, 20)

    println("Ручной поиск: ${indexOf(nums2, 5)}")
    println("Встроенный: ${nums2.indexOf(5)}")
}
```

![6](screenshots/task6.png)
