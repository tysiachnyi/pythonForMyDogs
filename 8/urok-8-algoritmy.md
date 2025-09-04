# Урок 8: Алгоритмы поиска и сортировки
**Время: 45 минут**

## Цели урока
- Изучить основные алгоритмы поиска: линейный и бинарный
- Освоить алгоритмы сортировки: пузырьковая, выборочная, быстрая, сортировка слиянием
- Понять когда использовать каждый алгоритм
- Реализовать алгоритмы на Python с анализом сложности
- Изучить встроенные функции Python для поиска и сортировки

## Алгоритмы поиска

### 1. Линейный поиск (Linear Search)

**Сложность**: O(n)  
**Принцип**: Проверяем каждый элемент по очереди до нахождения цели.

```python
def linear_search(arr, target):
    """
    Линейный поиск элемента в массиве
    Временная сложность: O(n)
    Пространственная сложность: O(1)
    """
    for i in range(len(arr)):
        if arr[i] == target:
            return i  # Возвращаем индекс найденного элемента
    return -1  # Элемент не найден

def linear_search_all_positions(arr, target):
    """Найти все позиции элемента"""
    positions = []
    for i in range(len(arr)):
        if arr[i] == target:
            positions.append(i)
    return positions

# Примеры использования
numbers = [64, 34, 25, 12, 22, 11, 90, 22]
print(f"Массив: {numbers}")

# Поиск одного элемента
index = linear_search(numbers, 22)
print(f"Элемент 22 найден на позиции: {index}")

# Поиск всех вхождений
all_positions = linear_search_all_positions(numbers, 22)
print(f"Все позиции элемента 22: {all_positions}")

# Поиск несуществующего элемента
index = linear_search(numbers, 99)
print(f"Элемент 99 найден на позиции: {index}")
```

### 2. Бинарный поиск (Binary Search)

**Сложность**: O(log n)  
**Требование**: Массив должен быть отсортирован!  
**Принцип**: Делим массив пополам, сравниваем с целью, продолжаем поиск в нужной половине.

```python
def binary_search(arr, target):
    """
    Бинарный поиск в отсортированном массиве
    Временная сложность: O(log n)
    Пространственная сложность: O(1)
    """
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2  # Находим средний индекс
        
        if arr[mid] == target:
            return mid  # Нашли элемент
        elif arr[mid] < target:
            left = mid + 1  # Ищем в правой половине
        else:
            right = mid - 1  # Ищем в левой половине
    
    return -1  # Элемент не найден

def binary_search_recursive(arr, target, left=0, right=None):
    """Рекурсивная версия бинарного поиска"""
    if right is None:
        right = len(arr) - 1
    
    if left > right:
        return -1  # Базовый случай: элемент не найден
    
    mid = (left + right) // 2
    
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, right)
    else:
        return binary_search_recursive(arr, target, left, mid - 1)

# Примеры использования
sorted_numbers = [11, 12, 22, 25, 34, 64, 90]
print(f"Отсортированный массив: {sorted_numbers}")

# Бинарный поиск
index = binary_search(sorted_numbers, 25)
print(f"Элемент 25 найден на позиции: {index}")

# Рекурсивный бинарный поиск
index_recursive = binary_search_recursive(sorted_numbers, 64)
print(f"Элемент 64 (рекурсивно) найден на позиции: {index_recursive}")

# Демонстрация эффективности
import time

# Большой отсортированный массив
big_array = list(range(100000))
target = 75000

# Линейный поиск
start = time.time()
linear_result = linear_search(big_array, target)
linear_time = time.time() - start

# Бинарный поиск
start = time.time()
binary_result = binary_search(big_array, target)
binary_time = time.time() - start

print(f"\nСравнение на массиве из 100,000 элементов:")
print(f"Линейный поиск: {linear_time:.6f}с")
print(f"Бинарный поиск: {binary_time:.6f}с")
print(f"Ускорение: {linear_time / binary_time:.1f}x")
```

## Алгоритмы сортировки

### 1. Пузырьковая сортировка (Bubble Sort)

**Сложность**: O(n²)  
**Принцип**: Сравниваем соседние элементы и меняем местами если они в неправильном порядке.

```python
def bubble_sort(arr):
    """
    Пузырьковая сортировка
    Временная сложность: O(n²)
    Пространственная сложность: O(1) - сортируем на месте
    """
    n = len(arr)
    arr = arr.copy()  # Создаем копию чтобы не изменять оригинал
    
    # Проходим по массиву n-1 раз
    for i in range(n - 1):
        # Флаг для оптимизации - если не было обменов, массив отсортирован
        swapped = False
        
        # В каждом проходе самый большой элемент "всплывает" в конец
        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]  # Обмен местами
                swapped = True
        
        # Если не было обменов, массив уже отсортирован
        if not swapped:
            break
    
    return arr

# Пример с визуализацией процесса
def bubble_sort_verbose(arr):
    """Пузырьковая сортировка с выводом промежуточных результатов"""
    n = len(arr)
    arr = arr.copy()
    
    print(f"Начальный массив: {arr}")
    
    for i in range(n - 1):
        print(f"\nПроход {i + 1}:")
        swapped = False
        
        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                print(f"  Меняем {arr[j]} и {arr[j + 1]}")
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        
        print(f"  Результат: {arr}")
        
        if not swapped:
            print("  Массив отсортирован!")
            break
    
    return arr

# Тестирование
numbers = [64, 34, 25, 12, 22, 11, 90]
print("=== Пузырьковая сортировка ===")
sorted_numbers = bubble_sort_verbose(numbers)
```

### 2. Сортировка выбором (Selection Sort)

**Сложность**: O(n²)  
**Принцип**: На каждом шаге находим минимальный элемент и ставим его на нужное место.

```python
def selection_sort(arr):
    """
    Сортировка выбором
    Временная сложность: O(n²)
    Пространственная сложность: O(1)
    """
    n = len(arr)
    arr = arr.copy()
    
    # Проходим по всем позициям
    for i in range(n - 1):
        # Находим индекс минимального элемента в неотсортированной части
        min_index = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_index]:
                min_index = j
        
        # Меняем местами текущий элемент с минимальным
        if min_index != i:
            arr[i], arr[min_index] = arr[min_index], arr[i]
    
    return arr

def selection_sort_verbose(arr):
    """Сортировка выбором с визуализацией"""
    n = len(arr)
    arr = arr.copy()
    
    print(f"Начальный массив: {arr}")
    
    for i in range(n - 1):
        print(f"\nШаг {i + 1}: Ищем минимум в {arr[i:]}")
        
        min_index = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_index]:
                min_index = j
        
        if min_index != i:
            print(f"  Минимум {arr[min_index]} меняем с {arr[i]}")
            arr[i], arr[min_index] = arr[min_index], arr[i]
        else:
            print(f"  Элемент {arr[i]} уже на своем месте")
        
        print(f"  Результат: {arr}")
    
    return arr

# Тестирование
numbers = [64, 25, 12, 22, 11]
print("\n=== Сортировка выбором ===")
sorted_numbers = selection_sort_verbose(numbers)
```

### 3. Сортировка вставками (Insertion Sort)

**Сложность**: O(n²) в худшем случае, O(n) в лучшем  
**Принцип**: Берем элемент и вставляем его в правильное место среди уже отсортированных.

```python
def insertion_sort(arr):
    """
    Сортировка вставками
    Временная сложность: O(n²) худшем случае, O(n) в лучшем
    Пространственная сложность: O(1)
    """
    arr = arr.copy()
    
    # Начинаем с второго элемента (первый считается отсортированным)
    for i in range(1, len(arr)):
        key = arr[i]  # Элемент, который нужно вставить
        j = i - 1     # Индекс последнего отсортированного элемента
        
        # Сдвигаем элементы вправо пока не найдем место для key
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        
        # Вставляем key на правильное место
        arr[j + 1] = key
    
    return arr

def insertion_sort_verbose(arr):
    """Сортировка вставками с визуализацией"""
    arr = arr.copy()
    print(f"Начальный массив: {arr}")
    
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        
        print(f"\nШаг {i}: Вставляем {key} в отсортированную часть {arr[:i]}")
        
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        
        arr[j + 1] = key
        print(f"  Результат: {arr}")
    
    return arr

# Тестирование
numbers = [12, 11, 13, 5, 6]
print("\n=== Сортировка вставками ===")
sorted_numbers = insertion_sort_verbose(numbers)
```

### 4. Быстрая сортировка (Quick Sort)

**Сложность**: O(n log n) в среднем, O(n²) в худшем случае  
**Принцип**: Выбираем опорный элемент, разделяем массив на части меньше и больше опорного, рекурсивно сортируем.

```python
def quick_sort(arr):
    """
    Быстрая сортировка
    Временная сложность: O(n log n) в среднем, O(n²) в худшем случае
    Пространственная сложность: O(log n) - для рекурсивных вызовов
    """
    if len(arr) <= 1:
        return arr
    
    pivot = arr[len(arr) // 2]  # Выбираем опорный элемент (средний)
    
    # Разделяем массив на три части
    left = [x for x in arr if x < pivot]      # Меньше опорного
    middle = [x for x in arr if x == pivot]   # Равные опорному
    right = [x for x in arr if x > pivot]     # Больше опорного
    
    # Рекурсивно сортируем левую и правую части
    return quick_sort(left) + middle + quick_sort(right)

def quick_sort_inplace(arr, low=0, high=None):
    """Быстрая сортировка на месте (более эффективная по памяти)"""
    if high is None:
        high = len(arr) - 1
    
    if low < high:
        # Разделяем массив и получаем индекс опорного элемента
        pivot_index = partition(arr, low, high)
        
        # Рекурсивно сортируем левую и правую части
        quick_sort_inplace(arr, low, pivot_index - 1)
        quick_sort_inplace(arr, pivot_index + 1, high)

def partition(arr, low, high):
    """Функция разделения для быстрой сортировки на месте"""
    pivot = arr[high]  # Выбираем последний элемент как опорный
    i = low - 1        # Индекс меньшего элемента
    
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1

# Тестирование
numbers = [64, 34, 25, 12, 22, 11, 90]
print("\n=== Быстрая сортировка ===")
print(f"Исходный массив: {numbers}")

# Простая версия
sorted_simple = quick_sort(numbers)
print(f"Отсортированный (простая версия): {sorted_simple}")

# Версия на месте
numbers_copy = numbers.copy()
quick_sort_inplace(numbers_copy)
print(f"Отсортированный (на месте): {numbers_copy}")
```

### 5. Сортировка слиянием (Merge Sort)

**Сложность**: O(n log n) всегда  
**Принцип**: Делим массив пополам, рекурсивно сортируем части, затем сливаем отсортированные части.

```python
def merge_sort(arr):
    """
    Сортировка слиянием
    Временная сложность: O(n log n) всегда
    Пространственная сложность: O(n)
    """
    if len(arr) <= 1:
        return arr
    
    # Делим массив пополам
    mid = len(arr) // 2
    left = arr[:mid]
    right = arr[mid:]
    
    # Рекурсивно сортируем обе половины
    left_sorted = merge_sort(left)
    right_sorted = merge_sort(right)
    
    # Сливаем отсортированные половины
    return merge(left_sorted, right_sorted)

def merge(left, right):
    """Слияние двух отсортированных массивов"""
    result = []
    i = j = 0
    
    # Сравниваем элементы и добавляем меньший в result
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

def merge_sort_verbose(arr, level=0):
    """Сортировка слиянием с визуализацией"""
    indent = "  " * level
    print(f"{indent}Сортируем: {arr}")
    
    if len(arr) <= 1:
        print(f"{indent}Базовый случай: {arr}")
        return arr
    
    mid = len(arr) // 2
    left = arr[:mid]
    right = arr[mid:]
    
    print(f"{indent}Делим на: {left} и {right}")
    
    left_sorted = merge_sort_verbose(left, level + 1)
    right_sorted = merge_sort_verbose(right, level + 1)
    
    result = merge(left_sorted, right_sorted)
    print(f"{indent}Сливаем {left_sorted} и {right_sorted} = {result}")
    
    return result

# Тестирование
numbers = [38, 27, 43, 3, 9, 82, 10]
print("\n=== Сортировка слиянием ===")
sorted_numbers = merge_sort_verbose(numbers)
print(f"Финальный результат: {sorted_numbers}")
```

## Сравнение алгоритмов сортировки

```python
import time
import random

def compare_sorting_algorithms():
    """Сравнение производительности алгоритмов сортировки"""
    
    # Алгоритмы для сравнения
    algorithms = {
        "Пузырьковая": bubble_sort,
        "Выбором": selection_sort, 
        "Вставками": insertion_sort,
        "Быстрая": quick_sort,
        "Слиянием": merge_sort,
        "Встроенная sorted()": sorted
    }
    
    # Размеры тестовых массивов
    sizes = [100, 1000, 5000]
    
    for size in sizes:
        print(f"\n=== Размер массива: {size} ===")
        
        # Генерируем случайный массив
        test_array = [random.randint(1, 1000) for _ in range(size)]
        
        for name, algorithm in algorithms.items():
            # Измеряем время выполнения
            start_time = time.time()
            
            if name == "Встроенная sorted()":
                sorted_array = algorithm(test_array)
            else:
                sorted_array = algorithm(test_array)
            
            end_time = time.time()
            execution_time = end_time - start_time
            
            print(f"{name:20}: {execution_time:.6f} секунд")
            
            # Для больших массивов пропускаем медленные алгоритмы
            if size > 1000 and name in ["Пузырьковая", "Выбором"]:
                print(f"{name:20}: пропущено (слишком медленно)")

# Запускаем сравнение
compare_sorting_algorithms()
```

## Встроенные функции Python

### Поиск с встроенными функциями

```python
def python_builtin_search():
    """Использование встроенных функций Python для поиска"""
    
    numbers = [64, 34, 25, 12, 22, 11, 90, 22]
    
    # Проверка наличия элемента
    print(f"22 в списке: {22 in numbers}")  # O(n)
    
    # Поиск индекса первого вхождения
    try:
        index = numbers.index(22)
        print(f"Первое вхождение 22 на позиции: {index}")
    except ValueError:
        print("Элемент не найден")
    
    # Подсчет количества вхождений
    count = numbers.count(22)
    print(f"Количество вхождений 22: {count}")
    
    # Поиск в строке
    text = "Python programming is fun"
    print(f"'prog' в тексте: {'prog' in text}")
    print(f"Позиция 'prog': {text.find('prog')}")  # -1 если не найдено
    print(f"Позиция 'prog': {text.index('prog')}")  # ValueError если не найдено
    
    # Поиск в словаре
    person = {"name": "Анна", "age": 25, "city": "Москва"}
    print(f"Ключ 'age' в словаре: {'age' in person}")  # O(1)
    print(f"Значение 25 в словаре: {25 in person.values()}")  # O(n)

python_builtin_search()
```

### Сортировка с встроенными функциями

```python
def python_builtin_sorting():
    """Использование встроенных функций Python для сортировки"""
    
    # Основные функции сортировки
    numbers = [64, 34, 25, 12, 22, 11, 90]
    
    # sorted() - создает новый отсортированный список
    sorted_numbers = sorted(numbers)
    print(f"Исходный: {numbers}")
    print(f"Отсортированный (sorted): {sorted_numbers}")
    
    # list.sort() - сортирует список на месте
    numbers_copy = numbers.copy()
    numbers_copy.sort()
    print(f"Отсортированный на месте (sort): {numbers_copy}")
    
    # Сортировка в обратном порядке
    reverse_sorted = sorted(numbers, reverse=True)
    print(f"Обратный порядок: {reverse_sorted}")
    
    # Сортировка строк
    words = ["python", "java", "javascript", "c++", "go"]
    print(f"Слова: {sorted(words)}")  # Лексикографический порядок
    print(f"По длине: {sorted(words, key=len)}")  # По длине строки
    print(f"По длине (убыв.): {sorted(words, key=len, reverse=True)}")
    
    # Сортировка сложных объектов
    students = [
        {"name": "Анна", "grade": 4.5, "age": 20},
        {"name": "Борис", "grade": 3.8, "age": 19},
        {"name": "Вера", "grade": 4.9, "age": 21},
        {"name": "Григорий", "grade": 3.2, "age": 18}
    ]
    
    # Сортировка по оценкам
    by_grade = sorted(students, key=lambda student: student["grade"])
    print("\nПо оценкам (возрастание):")
    for student in by_grade:
        print(f"  {student['name']}: {student['grade']}")
    
    # Сортировка по имени
    by_name = sorted(students, key=lambda student: student["name"])
    print("\nПо именам:")
    for student in by_name:
        print(f"  {student['name']}")
    
    # Многоуровневая сортировка
    by_grade_then_age = sorted(students, 
                               key=lambda s: (s["grade"], s["age"]), 
                               reverse=True)
    print("\nПо оценкам, затем по возрасту (убывание):")
    for student in by_grade_then_age:
        print(f"  {student['name']}: оценка {student['grade']}, возраст {student['age']}")

python_builtin_sorting()
```

## Практические задания

### Задание 1: Реализация поиска в реальном сценарии
```python
class StudentDatabase:
    """База данных студентов с различными алгоритмами поиска"""
    
    def __init__(self):
        self.students = []
        self.students_by_id = {}  # Для быстрого поиска по ID
    
    def add_student(self, student_id, name, grade):
        """Добавить студента"""
        student = {"id": student_id, "name": name, "grade": grade}
        self.students.append(student)
        self.students_by_id[student_id] = student
    
    def find_by_id_linear(self, student_id):
        """Поиск по ID линейным алгоритмом - O(n)"""
        for student in self.students:
            if student["id"] == student_id:
                return student
        return None
    
    def find_by_id_hash(self, student_id):
        """Поиск по ID через словарь - O(1)"""
        return self.students_by_id.get(student_id)
    
    def find_by_name(self, name):
        """Поиск по имени - O(n)"""
        found_students = []
        for student in self.students:
            if name.lower() in student["name"].lower():
                found_students.append(student)
        return found_students
    
    def get_top_students(self, n=5):
        """Получить топ N студентов по оценкам"""
        sorted_students = sorted(self.students, 
                               key=lambda s: s["grade"], 
                               reverse=True)
        return sorted_students[:n]

# Тестирование
db = StudentDatabase()

# Добавляем студентов
students_data = [
    (1, "Анна Иванова", 4.8),
    (2, "Борис Петров", 3.9),
    (3, "Вера Сидорова", 4.6),
    (4, "Григорий Козлов", 3.5),
    (5, "Дарья Новикова", 4.9)
]

for student_id, name, grade in students_data:
    db.add_student(student_id, name, grade)

# Тестируем поиск
print("=== Тестирование поиска ===")
student = db.find_by_id_linear(3)
print(f"Линейный поиск ID 3: {student}")

student = db.find_by_id_hash(3)
print(f"Хэш поиск ID 3: {student}")

found = db.find_by_name("ова")
print(f"Поиск по имени 'ова': {[s['name'] for s in found]}")

top_3 = db.get_top_students(3)
print(f"Топ 3 студента:")
for i, student in enumerate(top_3, 1):
    print(f"  {i}. {student['name']}: {student['grade']}")
```

### Задание 2: Анализ эффективности
```python
def efficiency_analysis():
    """Анализ эффективности различных подходов"""
    
    print("=== Анализ эффективности поиска дубликатов ===")
    
    # Тестовые данные
    sizes = [1000, 5000, 10000]
    
    for size in sizes:
        # Создаем массив с дубликатами
        test_data = list(range(size // 2)) * 2  # Каждое число встречается дважды
        random.shuffle(test_data)
        
        print(f"\nРазмер массива: {size}")
        
        # Способ 1: Наивный - O(n²)
        start_time = time.time()
        duplicates_naive = []
        for i in range(len(test_data)):
            for j in range(i + 1, len(test_data)):
                if test_data[i] == test_data[j] and test_data[i] not in duplicates_naive:
                    duplicates_naive.append(test_data[i])
                    break
        naive_time = time.time() - start_time
        
        # Способ 2: С использованием set - O(n)
        start_time = time.time()
        seen = set()
        duplicates_set = set()
        for item in test_data:
            if item in seen:
                duplicates_set.add(item)
            else:
                seen.add(item)
        set_time = time.time() - start_time
        
        # Способ 3: Со словарем для подсчета - O(n)
        start_time = time.time()
        count_dict = {}
        for item in test_data:
            count_dict[item] = count_dict.get(item, 0) + 1
        duplicates_dict = [k for k, v in count_dict.items() if v > 1]
        dict_time = time.time() - start_time
        
        print(f"  Наивный алгоритм (O(n²)): {naive_time:.6f}с")
        print(f"  С множеством (O(n)):      {set_time:.6f}с")
        print(f"  Со словарем (O(n)):       {dict_time:.6f}с")
        
        if naive_time > 0:
            print(f"  Ускорение (set):  {naive_time / set_time:.1f}x")
            print(f"  Ускорение (dict): {naive_time / dict_time:.1f}x")

efficiency_analysis()
```

## Резюме урока

В этом уроке вы изучили:

### Алгоритмы поиска:
- ✅ **Линейный поиск**: O(n) - простой, работает с любыми данными
- ✅ **Бинарный поиск**: O(log n) - быстрый, но требует сортированных данных

### Алгоритмы сортировки:
- ✅ **Пузырьковая**: O(n²) - простая, но медленная
- ✅ **Выбором**: O(n²) - минимум обменов
- ✅ **Вставками**: O(n²), но O(n) для почти отсортированных данных
- ✅ **Быстрая**: O(n log n) в среднем - очень эффективная
- ✅ **Слиянием**: O(n log n) всегда - стабильная производительность

### Практические навыки:
- ✅ Анализ сложности алгоритмов
- ✅ Выбор подходящего алгоритма для задачи
- ✅ Использование встроенных функций Python
- ✅ Оптимизация кода через правильные структуры данных

### Рекомендации:
- Для небольших массивов (< 50): любой алгоритм подойдет
- Для поиска: используйте `in`, `index()`, `find()`  
- Для сортировки: используйте `sorted()` или `list.sort()`
- Для больших данных: рассматривайте словари и множества для поиска

**Следующий урок:** Работа с файлами и обработка ошибок