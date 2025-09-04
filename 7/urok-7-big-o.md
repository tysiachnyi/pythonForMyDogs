# Урок 7: Big O notation и анализ сложности алгоритмов
**Время: 30 минут**

## Цели урока
- Понять что такое Big O notation
- Изучить основные классы сложности алгоритмов
- Научиться анализировать временную и пространственную сложность
- Освоить практические примеры на Python
- Понять важность выбора эффективных алгоритмов

## Что такое Big O notation?

**Big O notation** — это математический способ описания того, как время выполнения или объем памяти алгоритма растет с увеличением размера входных данных.

### Зачем нужен анализ сложности?
- Предсказать, как алгоритм будет работать на больших данных
- Сравнить эффективность разных алгоритмов
- Выбрать оптимальное решение для задачи
- Избежать проблем с производительностью

### Основные правила Big O:
1. **Игнорируем константы**: O(2n) = O(n)
2. **Берем наихудший случай**: максимальное время выполнения
3. **Игнорируем младшие слагаемые**: O(n² + n) = O(n²)

## Основные классы сложности

### 1. O(1) - Константная сложность

Время выполнения не зависит от размера входных данных.

```python
def get_first_element(arr):
    """Получить первый элемент массива - O(1)"""
    if arr:
        return arr[0]
    return None

def check_even(number):
    """Проверить четность числа - O(1)"""
    return number % 2 == 0

# Примеры
numbers = [1, 2, 3, 4, 5, 1000, 2000, 3000]  # Любой размер
print(get_first_element(numbers))  # Всегда одинаковое время
print(check_even(1000000))         # Всегда одинаковое время

# Доступ к элементу словаря по ключу - тоже O(1)
person = {"name": "Анна", "age": 25}
print(person["name"])  # O(1)
```

**График**: Горизонтальная линия - время не растет с увеличением n.

### 2. O(log n) - Логарифмическая сложность

Время растет логарифмически. Часто в алгоритмах "разделяй и властвуй".

```python
def binary_search(arr, target):
    """Бинарный поиск в отсортированном массиве - O(log n)"""
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1

# Пример: в массиве из 1000 элементов нужно максимум ~10 шагов
numbers = list(range(1000))  # [0, 1, 2, ..., 999]
index = binary_search(numbers, 750)
print(f"Элемент 750 найден на позиции {index}")

def power(base, exp):
    """Возведение в степень за O(log n) с использованием "быстрого возведения" """
    if exp == 0:
        return 1
    if exp == 1:
        return base
    
    if exp % 2 == 0:
        half_power = power(base, exp // 2)
        return half_power * half_power
    else:
        return base * power(base, exp - 1)

print(f"2^10 = {power(2, 10)}")  # Вместо 10 умножений - только ~3-4
```

### 3. O(n) - Линейная сложность

Время растет пропорционально размеру входных данных.

```python
def find_max(arr):
    """Найти максимальный элемент - O(n)"""
    if not arr:
        return None
    
    max_val = arr[0]
    for item in arr:  # Проходим по всем элементам
        if item > max_val:
            max_val = item
    return max_val

def count_occurrences(arr, target):
    """Подсчитать количество вхождений элемента - O(n)"""
    count = 0
    for item in arr:  # Проходим по всем элементам
        if item == target:
            count += 1
    return count

def print_all_elements(arr):
    """Вывести все элементы - O(n)"""
    for item in arr:  # Каждый элемент выводится один раз
        print(item)

# Примеры
numbers = [3, 7, 2, 9, 1, 5, 8]
print(f"Максимум: {find_max(numbers)}")
print(f"Количество троек: {count_occurrences(numbers, 3)}")

# Время выполнения растет линейно с размером массива
```

### 4. O(n log n) - Линейно-логарифмическая сложность

Комбинация линейной и логарифмической сложности. Типично для эффективных алгоритмов сортировки.

```python
def merge_sort(arr):
    """Сортировка слиянием - O(n log n)"""
    if len(arr) <= 1:
        return arr
    
    # Разделяем массив пополам - log n уровней
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    # Сливаем отсортированные половины - O(n) на каждом уровне
    return merge(left, right)

def merge(left, right):
    """Слияние двух отсортированных массивов"""
    result = []
    i = j = 0
    
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    
    # Добавляем оставшиеся элементы
    result.extend(left[i:])
    result.extend(right[j:])
    return result

# Пример
unsorted = [64, 34, 25, 12, 22, 11, 90]
sorted_arr = merge_sort(unsorted)
print(f"Отсортированный массив: {sorted_arr}")

# Встроенная функция sorted() тоже O(n log n)
quick_sorted = sorted([5, 2, 8, 1, 9])
print(f"Быстрая сортировка: {quick_sorted}")
```

### 5. O(n²) - Квадратичная сложность

Время растет квадратично. Часто в алгоритмах с вложенными циклами.

```python
def bubble_sort(arr):
    """Пузырьковая сортировка - O(n²)"""
    n = len(arr)
    arr = arr.copy()  # Не изменяем оригинал
    
    for i in range(n):
        for j in range(0, n - i - 1):  # Вложенный цикл!
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    
    return arr

def find_duplicates(arr):
    """Найти все дубликаты (неэффективный способ) - O(n²)"""
    duplicates = []
    
    for i in range(len(arr)):
        for j in range(i + 1, len(arr)):  # Сравниваем каждый с каждым
            if arr[i] == arr[j] and arr[i] not in duplicates:
                duplicates.append(arr[i])
    
    return duplicates

def matrix_multiply(A, B):
    """Умножение матриц - O(n³) для квадратных матриц"""
    rows_A, cols_A = len(A), len(A[0])
    rows_B, cols_B = len(B), len(B[0])
    
    if cols_A != rows_B:
        raise ValueError("Матрицы нельзя перемножить")
    
    # Создаем результирующую матрицу
    result = [[0] * cols_B for _ in range(rows_A)]
    
    # Тройной вложенный цикл - O(n³)
    for i in range(rows_A):
        for j in range(cols_B):
            for k in range(cols_A):
                result[i][j] += A[i][k] * B[k][j]
    
    return result

# Примеры
numbers = [64, 34, 25, 12, 22, 11, 90]
print(f"Пузырьковая сортировка: {bubble_sort(numbers)}")
print(f"Дубликаты в [1,2,2,3,3,4]: {find_duplicates([1,2,2,3,3,4])}")
```

### 6. O(2ⁿ) - Экспоненциальная сложность

**ОПАСНО!** Время удваивается с каждым новым элементом.

```python
def fibonacci_naive(n):
    """Наивное вычисление чисел Фибоначчи - O(2^n)"""
    if n <= 1:
        return n
    return fibonacci_naive(n - 1) + fibonacci_naive(n - 2)

def fibonacci_optimized(n, memo={}):
    """Оптимизированное вычисление с мемоизацией - O(n)"""
    if n in memo:
        return memo[n]
    
    if n <= 1:
        return n
    
    memo[n] = fibonacci_optimized(n - 1, memo) + fibonacci_optimized(n - 2, memo)
    return memo[n]

# Сравнение производительности
import time

def measure_time(func, n):
    start = time.time()
    result = func(n)
    end = time.time()
    return result, end - start

# Тестирование
for n in [10, 20, 30]:
    # Наивный алгоритм
    if n <= 30:  # Больше 30 будет долго!
        result1, time1 = measure_time(fibonacci_naive, n)
        print(f"Наивный F({n}) = {result1}, время: {time1:.4f}с")
    
    # Оптимизированный алгоритм
    result2, time2 = measure_time(fibonacci_optimized, n)
    print(f"Оптимизированный F({n}) = {result2}, время: {time2:.6f}с")
    print("-" * 40)
```

## Анализ сложности на практике

### Правила анализа:

1. **Последовательные операции** - складываем: O(n) + O(m) = O(n + m)
2. **Вложенные операции** - умножаем: O(n) * O(m) = O(n * m)
3. **Берем максимум**: O(n² + n) = O(n²)

```python
def complex_algorithm(arr1, arr2):
    """Анализ сложного алгоритма"""
    n, m = len(arr1), len(arr2)
    
    # Шаг 1: O(n) - проход по первому массиву
    max1 = max(arr1) if arr1 else 0
    
    # Шаг 2: O(m) - проход по второму массиву  
    max2 = max(arr2) if arr2 else 0
    
    # Шаг 3: O(n * m) - вложенные циклы
    pairs = []
    for i in arr1:
        for j in arr2:
            if i + j > max1:
                pairs.append((i, j))
    
    # Шаг 4: O(k log k), где k = len(pairs) ≤ n*m
    pairs.sort()
    
    # Итоговая сложность: O(n) + O(m) + O(n*m) + O(k log k) = O(n*m + k log k)
    # В худшем случае: O(n*m log(n*m))
    
    return pairs[:10]  # Возвращаем первые 10 пар

# Пример использования
arr1 = [1, 3, 5]
arr2 = [2, 4, 6]
result = complex_algorithm(arr1, arr2)
print(f"Первые 10 пар: {result}")
```

## Сравнение эффективности алгоритмов

```python
import time
import random

def performance_comparison():
    """Сравнение производительности разных алгоритмов поиска"""
    
    # Генерируем тестовые данные
    sizes = [100, 1000, 10000, 100000]
    
    for size in sizes:
        arr = list(range(size))  # Отсортированный массив
        target = random.randint(0, size - 1)
        
        print(f"\nРазмер массива: {size}")
        
        # Линейный поиск O(n)
        start = time.time()
        linear_result = linear_search(arr, target)
        linear_time = time.time() - start
        
        # Бинарный поиск O(log n) 
        start = time.time()
        binary_result = binary_search(arr, target)
        binary_time = time.time() - start
        
        print(f"Линейный поиск:  {linear_time:.6f}с, результат: {linear_result}")
        print(f"Бинарный поиск:  {binary_time:.6f}с, результат: {binary_result}")
        
        if binary_time > 0:
            speedup = linear_time / binary_time
            print(f"Ускорение: {speedup:.2f}x")

def linear_search(arr, target):
    """Линейный поиск - O(n)"""
    for i, item in enumerate(arr):
        if item == target:
            return i
    return -1

# Запускаем сравнение
performance_comparison()
```

## Практические рекомендации

### Выбор структуры данных:

```python
# Сравнение операций с разными структурами данных
def data_structure_comparison():
    """Сравнение эффективности операций"""
    
    # Список vs Множество для проверки принадлежности
    large_list = list(range(10000))
    large_set = set(range(10000))
    
    target = 9999  # Элемент в конце
    
    # Поиск в списке - O(n)
    start = time.time()
    found_in_list = target in large_list
    list_time = time.time() - start
    
    # Поиск в множестве - O(1)
    start = time.time()
    found_in_set = target in large_set
    set_time = time.time() - start
    
    print(f"Поиск в списке (O(n)):     {list_time:.6f}с")
    print(f"Поиск в множестве (O(1)):  {set_time:.6f}с")
    print(f"Ускорение: {list_time / set_time:.0f}x")

data_structure_comparison()

# Рекомендации по выбору:
recommendations = {
    "Нужен быстрый поиск": "set или dict",
    "Нужен порядок элементов": "list",
    "Нужны уникальные элементы": "set", 
    "Нужны пары ключ-значение": "dict",
    "Неизменяемые данные": "tuple",
    "Математические операции": "set"
}

print("\n=== Рекомендации по структурам данных ===")
for use_case, recommendation in recommendations.items():
    print(f"{use_case}: {recommendation}")
```

## Пространственная сложность

Big O также описывает использование памяти:

```python
def space_complexity_examples():
    """Примеры пространственной сложности"""
    
    def constant_space(arr):
        """O(1) пространственная сложность"""
        max_val = arr[0]
        for item in arr[1:]:  # Используем только одну переменную
            if item > max_val:
                max_val = item
        return max_val
    
    def linear_space(arr):
        """O(n) пространственная сложность"""
        doubled = []  # Создаем новый массив размером n
        for item in arr:
            doubled.append(item * 2)
        return doubled
    
    def quadratic_space(n):
        """O(n²) пространственная сложность"""
        matrix = []  # Создаем матрицу n x n
        for i in range(n):
            row = []
            for j in range(n):
                row.append(i * j)
            matrix.append(row)
        return matrix
    
    # Примеры
    arr = [1, 5, 3, 9, 2]
    print(f"Максимум (O(1) память): {constant_space(arr)}")
    print(f"Удвоенные (O(n) память): {linear_space(arr)}")
    print(f"Матрица 3x3 (O(n²) память):")
    
    matrix = quadratic_space(3)
    for row in matrix:
        print(f"  {row}")

space_complexity_examples()
```

## Практические задания

### Задание 1: Анализ алгоритмов
```python
def analyze_algorithms():
    """Определите временную сложность каждого алгоритма"""
    
    def algorithm_a(arr):
        """Какая сложность у этого алгоритма?"""
        for i in range(len(arr)):
            print(arr[i])
        # Ответ: O(n) - один проход по массиву
    
    def algorithm_b(arr):
        """Какая сложность у этого алгоритма?"""
        for i in range(len(arr)):
            for j in range(len(arr)):
                if i != j and arr[i] == arr[j]:
                    return True
        return False
        # Ответ: O(n²) - вложенные циклы
    
    def algorithm_c(arr):
        """Какая сложность у этого алгоритма?"""
        arr.sort()  # O(n log n)
        for i in range(len(arr) - 1):  # O(n)
            if arr[i] == arr[i + 1]:
                return True
        return False
        # Ответ: O(n log n) - доминирует сортировка
    
    # Все три алгоритма ищут дубликаты, но с разной эффективностью!
    test_arr = [1, 2, 3, 4, 5, 3]
    
    print("Поиск дубликатов разными способами:")
    print(f"Алгоритм A (O(n²)): {algorithm_b(test_arr)}")
    print(f"Алгоритм B (O(n log n)): {algorithm_c(test_arr)}")
    
    # Самый эффективный способ - O(n) с множеством:
    def find_duplicates_optimal(arr):
        seen = set()
        for item in arr:
            if item in seen:
                return True
            seen.add(item)
        return False
    
    print(f"Оптимальный алгоритм (O(n)): {find_duplicates_optimal(test_arr)}")

analyze_algorithms()
```

## Резюме урока

В этом уроке вы изучили:

- ✅ **Big O notation** для описания сложности алгоритмов
- ✅ Основные классы сложности: O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ)
- ✅ Правила анализа: игнорирование констант, выбор худшего случая
- ✅ Временную и пространственную сложность
- ✅ Практические примеры на Python с измерением производительности
- ✅ Как выбирать эффективные алгоритмы и структуры данных

### Ключевые выводы:
1. **O(1), O(log n), O(n)** — хорошие сложности
2. **O(n log n)** — приемлемо для сортировки 
3. **O(n²)** — плохо для больших данных
4. **O(2ⁿ)** — избегать любой ценой!
5. Правильный выбор структуры данных может кардинально изменить производительность

**Следующий урок:** Алгоритмы поиска и сортировки