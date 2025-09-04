# Урок 3: Структуры данных (списки, словари, кортежи)
**Время: 45 минут**

## Цели урока
- Изучить основные коллекции в Python
- Освоить работу со списками (list)
- Понять словари (dict) и их применение
- Изучить кортежи (tuple) и множества (set)
- Научиться выбирать подходящую структуру данных

## Списки (Lists)

Список — это упорядоченная коллекция элементов, которая может изменяться.

### Создание списков
```python
# Пустой список
empty_list = []
numbers = [1, 2, 3, 4, 5]
names = ["Анна", "Борис", "Вера"]
mixed = [1, "hello", 3.14, True]

print(numbers)      # [1, 2, 3, 4, 5]
print(len(numbers)) # 5 - длина списка
```

### Доступ к элементам
```python
fruits = ["яблоко", "банан", "апельсин", "груша"]

# Доступ по индексу (начинается с 0)
print(fruits[0])    # яблоко
print(fruits[1])    # банан
print(fruits[-1])   # груша (последний элемент)
print(fruits[-2])   # апельсин (предпоследний)
```

### Срезы (Slicing)
```python
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print(numbers[2:5])    # [2, 3, 4] - с 2 по 4 включительно
print(numbers[:3])     # [0, 1, 2] - с начала до 2 включительно
print(numbers[7:])     # [7, 8, 9] - с 7 до конца
print(numbers[::2])    # [0, 2, 4, 6, 8] - каждый второй элемент
print(numbers[::-1])   # [9, 8, 7, 6, 5, 4, 3, 2, 1, 0] - обратный порядок
```

### Методы списков
```python
fruits = ["яблоко", "банан"]

# Добавление элементов
fruits.append("апельсин")        # Добавить в конец
fruits.insert(1, "киви")         # Вставить на позицию 1
print(fruits)  # ['яблоко', 'киви', 'банан', 'апельсин']

# Удаление элементов
fruits.remove("киви")            # Удалить по значению
last_fruit = fruits.pop()        # Удалить и вернуть последний
print(last_fruit)               # апельсин
print(fruits)                   # ['яблоко', 'банан']

# Другие полезные методы
numbers = [3, 1, 4, 1, 5, 9, 2]
print(numbers.count(1))         # 2 - количество единиц
print(numbers.index(4))         # 2 - индекс первого вхождения 4

numbers.sort()                  # Сортировка на месте
print(numbers)                  # [1, 1, 2, 3, 4, 5, 9]

numbers.reverse()               # Обратить порядок
print(numbers)                  # [9, 5, 4, 3, 2, 1, 1]
```

### Списковые включения (List Comprehensions)
```python
# Создание списка квадратов чисел от 1 до 5
squares = [x**2 for x in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]

# С условием - только четные квадраты
even_squares = [x**2 for x in range(1, 11) if x % 2 == 0]
print(even_squares)  # [4, 16, 36, 64, 100]

# Преобразование строк
words = ["hello", "world", "python"]
upper_words = [word.upper() for word in words]
print(upper_words)  # ['HELLO', 'WORLD', 'PYTHON']
```

## Словари (Dictionaries)

Словарь — это неупорядоченная коллекция пар "ключ-значение".

### Создание словарей
```python
# Пустой словарь
empty_dict = {}

# Словарь с данными
student = {
    "name": "Анна",
    "age": 20,
    "grade": 4.5,
    "subjects": ["математика", "физика"]
}

# Альтернативный способ создания
person = dict(name="Иван", age=25, city="Москва")
print(person)  # {'name': 'Иван', 'age': 25, 'city': 'Москва'}
```

### Работа со словарями
```python
student = {"name": "Анна", "age": 20, "grade": 4.5}

# Доступ к значениям
print(student["name"])           # Анна
print(student.get("age"))        # 20
print(student.get("phone", "Не указан"))  # Не указан (значение по умолчанию)

# Изменение и добавление
student["age"] = 21              # Изменить существующее значение
student["phone"] = "+7-123-456"  # Добавить новый ключ
print(student)

# Удаление
del student["phone"]             # Удалить ключ
removed_grade = student.pop("grade", 0)  # Удалить и получить значение
print(f"Удаленная оценка: {removed_grade}")
```

### Методы словарей
```python
student = {"name": "Анна", "age": 20, "city": "Москва"}

# Получение ключей, значений, пар
print(list(student.keys()))      # ['name', 'age', 'city']
print(list(student.values()))    # ['Анна', 20, 'Москва']  
print(list(student.items()))     # [('name', 'Анна'), ('age', 20), ('city', 'Москва')]

# Проверка наличия ключа
if "name" in student:
    print(f"Имя студента: {student['name']}")

# Объединение словарей (Python 3.9+)
additional_info = {"phone": "+7-123", "email": "anna@mail.ru"}
student.update(additional_info)
print(student)
```

## Кортежи (Tuples)

Кортеж — это неизменяемая упорядоченная коллекция элементов.

```python
# Создание кортежей
coordinates = (10, 20)
colors = ("красный", "зеленый", "синий")
mixed_tuple = (1, "hello", 3.14)

# Кортеж из одного элемента (нужна запятая!)
single = (42,)
print(type(single))  # <class 'tuple'>

# Доступ к элементам (как в списках)
print(coordinates[0])  # 10
print(colors[-1])      # синий

# Распаковка кортежей
x, y = coordinates
print(f"x = {x}, y = {y}")  # x = 10, y = 20

# Полезно для возврата нескольких значений из функции
def get_name_age():
    return "Анна", 25

name, age = get_name_age()
print(f"{name} имеет возраст {age}")
```

### Когда использовать кортежи:
- Данные не должны изменяться
- Координаты, RGB цвета
- Возврат нескольких значений из функций
- Ключи в словарях (списки нельзя использовать как ключи!)

## Множества (Sets)

Множество — это неупорядоченная коллекция уникальных элементов.

```python
# Создание множеств
numbers = {1, 2, 3, 4, 5}
fruits = {"яблоко", "банан", "яблоко", "апельсин"}  # дубликаты удаляются
print(fruits)  # {'апельсин', 'банан', 'яблоко'}

# Из списка в множество (удаление дубликатов)
numbers_list = [1, 2, 2, 3, 3, 3, 4]
unique_numbers = set(numbers_list)
print(unique_numbers)  # {1, 2, 3, 4}

# Операции с множествами
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

print(set1.union(set2))         # {1, 2, 3, 4, 5, 6} - объединение
print(set1.intersection(set2))  # {3, 4} - пересечение
print(set1.difference(set2))    # {1, 2} - разность

# Добавление и удаление элементов
fruits = {"яблоко", "банан"}
fruits.add("апельсин")
fruits.remove("банан")  # ошибка если элемента нет
fruits.discard("груша") # не ошибка если элемента нет
print(fruits)
```

## Вложенные структуры данных

```python
# Список словарей
students = [
    {"name": "Анна", "age": 20, "subjects": ["математика", "физика"]},
    {"name": "Борис", "age": 19, "subjects": ["история", "литература"]},
    {"name": "Вера", "age": 21, "subjects": ["химия", "биология"]}
]

# Доступ к данным
print(students[0]["name"])                    # Анна
print(students[1]["subjects"][0])             # история

# Словарь со списками
company = {
    "название": "ТехКомпания",
    "сотрудники": ["Алексей", "Мария", "Дмитрий"],
    "отделы": {
        "IT": ["программист", "системный администратор"],
        "HR": ["менеджер по кадрам"]
    }
}

print(company["отделы"]["IT"][0])  # программист
```

## Практические задания

### Задание 1: Управление списком задач
```python
# Создайте систему управления задачами
tasks = []

def add_task(task):
    tasks.append(task)
    print(f"Задача '{task}' добавлена")

def show_tasks():
    if tasks:
        print("Ваши задачи:")
        for i, task in enumerate(tasks, 1):
            print(f"{i}. {task}")
    else:
        print("Задач нет")

def complete_task(index):
    if 0 <= index < len(tasks):
        completed = tasks.pop(index)
        print(f"Задача '{completed}' выполнена!")
    else:
        print("Неверный номер задачи")

# Тестирование
add_task("Изучить Python")
add_task("Сделать домашнее задание")
show_tasks()
complete_task(0)
show_tasks()
```

### Задание 2: Телефонная книга
```python
# Создайте телефонную книгу
phone_book = {}

def add_contact(name, phone):
    phone_book[name] = phone
    print(f"Контакт {name}: {phone} добавлен")

def find_contact(name):
    if name in phone_book:
        print(f"{name}: {phone_book[name]}")
    else:
        print(f"Контакт {name} не найден")

def show_all_contacts():
    if phone_book:
        print("Все контакты:")
        for name, phone in phone_book.items():
            print(f"{name}: {phone}")
    else:
        print("Телефонная книга пуста")

# Тестирование
add_contact("Анна", "+7-123-456-789")
add_contact("Борис", "+7-987-654-321")
show_all_contacts()
find_contact("Анна")
find_contact("Вера")
```

### Задание 3: Анализ оценок
```python
# Анализ успеваемости студентов
grades = {
    "Анна": [5, 4, 5, 4, 5],
    "Борис": [3, 4, 3, 4, 4],
    "Вера": [5, 5, 4, 5, 5],
    "Григорий": [2, 3, 2, 3, 3]
}

def calculate_average(student_grades):
    return sum(student_grades) / len(student_grades)

def get_top_students(grades_dict, min_average=4.0):
    top_students = []
    for name, student_grades in grades_dict.items():
        avg = calculate_average(student_grades)
        if avg >= min_average:
            top_students.append((name, avg))
    return top_students

# Анализ
print("Средние оценки:")
for name, student_grades in grades.items():
    avg = calculate_average(student_grades)
    print(f"{name}: {avg:.2f}")

print("\nОтличники (средний балл >= 4.0):")
top_students = get_top_students(grades)
for name, avg in top_students:
    print(f"{name}: {avg:.2f}")
```

## Сравнение структур данных

| Структура | Изменяемая | Упорядочена | Дубликаты | Использование |
|-----------|------------|-------------|-----------|---------------|
| `list` | Да | Да | Да | Список элементов, которые нужно изменять |
| `tuple` | Нет | Да | Да | Неизменяемые данные, координаты |
| `dict` | Да | Нет* | Ключи - нет, значения - да | Связь ключ-значение |
| `set` | Да | Нет | Нет | Уникальные элементы, математические операции |

*В Python 3.7+ словари сохраняют порядок вставки

## Резюме урока

В этом уроке вы изучили:
- ✅ Списки: создание, доступ к элементам, методы, список включения
- ✅ Словари: пары ключ-значение, методы, итерация
- ✅ Кортежи: неизменяемые последовательности, распаковка
- ✅ Множества: уникальные элементы, операции
- ✅ Вложенные структуры данных
- ✅ Как выбрать подходящую структуру данных

**Следующий урок:** Условные операторы и циклы