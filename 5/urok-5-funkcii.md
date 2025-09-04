# Урок 5: Функции и области видимости
**Время: 45 минут**

## Цели урока
- Научиться создавать и использовать функции
- Понять параметры и аргументы функций
- Изучить возврат значений из функций
- Освоить области видимости (scope)
- Изучить lambda-функции и встроенные функции

## Что такое функции?

Функция — это именованный блок кода, который выполняет определенную задачу. Функции помогают:
- Избежать повторения кода
- Разбить программу на логические части
- Упростить тестирование и отладку
- Сделать код более читаемым

## Создание функций

### Базовый синтаксис
```python
def function_name():
    """Документация функции (docstring)"""
    # Тело функции
    pass

# Пример простой функции
def greet():
    """Функция приветствия"""
    print("Привет, мир!")
    print("Добро пожаловать в Python!")

# Вызов функции
greet()
```

### Функции с параметрами
```python
def greet_person(name):
    """Приветствие конкретного человека"""
    print(f"Привет, {name}!")
    print("Рад тебя видеть!")

# Вызовы с разными аргументами
greet_person("Анна")
greet_person("Борис")

# Функция с несколькими параметрами
def introduce(name, age, city):
    """Представление человека"""
    print(f"Меня зовут {name}")
    print(f"Мне {age} лет")
    print(f"Я живу в городе {city}")

introduce("Алексей", 25, "Москва")
```

### Значения по умолчанию
```python
def greet_with_title(name, title="товарищ"):
    """Приветствие с обращением"""
    print(f"Здравствуйте, {title} {name}!")

greet_with_title("Петров")                    # Использует значение по умолчанию
greet_with_title("Иванова", "мисс")           # Переопределяет значение

def create_profile(name, age, city="Не указан", occupation="Студент"):
    profile = {
        "имя": name,
        "возраст": age,
        "город": city,
        "профессия": occupation
    }
    return profile

# Различные варианты вызова
profile1 = create_profile("Анна", 20)
profile2 = create_profile("Борис", 25, "Санкт-Петербург")
profile3 = create_profile("Вера", 30, "Казань", "Программист")
```

## Возврат значений

### Оператор return
```python
def add_numbers(a, b):
    """Сложение двух чисел"""
    result = a + b
    return result

# Использование возвращаемого значения
sum_result = add_numbers(5, 3)
print(f"5 + 3 = {sum_result}")

# Можно сразу использовать в выражениях
total = add_numbers(10, 20) * 2
print(f"Удвоенная сумма: {total}")
```

### Возврат нескольких значений
```python
def get_name_parts(full_name):
    """Разделяет полное имя на части"""
    parts = full_name.split()
    if len(parts) >= 2:
        first_name = parts[0]
        last_name = parts[-1]
        return first_name, last_name
    else:
        return full_name, ""

# Распаковка возвращаемых значений
first, last = get_name_parts("Иван Петров")
print(f"Имя: {first}, Фамилия: {last}")

# Можно получить как кортеж
name_parts = get_name_parts("Анна Сергеевна Иванова")
print(name_parts)  # ('Анна', 'Иванова')
```

### Ранний возврат
```python
def check_password(password):
    """Проверяет пароль на соответствие требованиям"""
    if len(password) < 8:
        return False, "Пароль слишком короткий"
    
    if not any(c.isdigit() for c in password):
        return False, "Пароль должен содержать цифры"
    
    if not any(c.isupper() for c in password):
        return False, "Пароль должен содержать заглавные буквы"
    
    return True, "Пароль подходит"

# Тестирование
passwords = ["123", "password", "Password", "Password123"]
for pwd in passwords:
    is_valid, message = check_password(pwd)
    print(f"'{pwd}': {message}")
```

## Типы аргументов

### Позиционные аргументы
```python
def describe_pet(name, animal_type, age):
    print(f"У меня есть {animal_type} по имени {name}, ему {age} лет")

describe_pet("Шарик", "собака", 3)  # Порядок важен!
```

### Именованные аргументы
```python
def describe_pet(name, animal_type, age):
    print(f"У меня есть {animal_type} по имени {name}, ему {age} лет")

# Можно указывать имена параметров
describe_pet(animal_type="кошка", name="Мурка", age=2)
describe_pet("Рекс", age=5, animal_type="собака")
```

### *args - переменное количество позиционных аргументов
```python
def sum_all(*numbers):
    """Сумма всех переданных чисел"""
    total = 0
    for num in numbers:
        total += num
    return total

print(sum_all(1, 2, 3))           # 6
print(sum_all(10, 20, 30, 40))    # 100
print(sum_all())                  # 0

def print_info(name, *hobbies):
    """Выводит имя и хобби"""
    print(f"Имя: {name}")
    if hobbies:
        print("Хобби:")
        for hobby in hobbies:
            print(f"  - {hobby}")
    else:
        print("Хобби не указаны")

print_info("Анна", "чтение", "плавание", "музыка")
print_info("Борис")
```

### **kwargs - переменное количество именованных аргументов
```python
def create_user_profile(name, **details):
    """Создает профиль пользователя"""
    profile = {"имя": name}
    
    for key, value in details.items():
        profile[key] = value
    
    return profile

profile1 = create_user_profile("Анна", возраст=25, город="Москва")
profile2 = create_user_profile("Борис", возраст=30, город="СПб", профессия="Программист")
print(profile1)
print(profile2)
```

### Комбинирование всех типов
```python
def complex_function(required_arg, default_arg="по умолчанию", *args, **kwargs):
    print(f"Обязательный аргумент: {required_arg}")
    print(f"Аргумент по умолчанию: {default_arg}")
    
    if args:
        print(f"Дополнительные позиционные аргументы: {args}")
    
    if kwargs:
        print("Именованные аргументы:")
        for key, value in kwargs.items():
            print(f"  {key}: {value}")

complex_function("обязательный", "измененный", 1, 2, 3, name="Анна", age=25)
```

## Области видимости (Scope)

### Локальные и глобальные переменные
```python
# Глобальная переменная
global_var = "Я глобальная"

def test_scope():
    # Локальная переменная
    local_var = "Я локальная"
    print(f"Внутри функции: {global_var}")  # Доступ к глобальной
    print(f"Внутри функции: {local_var}")   # Доступ к локальной

test_scope()
print(f"Вне функции: {global_var}")  # Работает
# print(local_var)  # Ошибка! Локальная переменная недоступна
```

### Изменение глобальных переменных
```python
counter = 0  # Глобальная переменная

def increment():
    global counter  # Объявляем, что хотим изменить глобальную переменную
    counter += 1
    print(f"Счетчик: {counter}")

increment()  # Счетчик: 1
increment()  # Счетчик: 2
print(f"Финальное значение: {counter}")  # 2
```

### Затенение переменных
```python
name = "Глобальное имя"

def test_shadowing():
    name = "Локальное имя"  # Затеняет глобальную переменную
    print(f"Внутри функции: {name}")

test_shadowing()            # Внутри функции: Локальное имя
print(f"Вне функции: {name}")  # Вне функции: Глобальное имя
```

## Lambda-функции

Lambda-функции — это анонимные функции для коротких операций.

### Базовый синтаксис
```python
# Обычная функция
def square(x):
    return x ** 2

# Эквивалентная lambda-функция
square_lambda = lambda x: x ** 2

print(square(5))        # 25
print(square_lambda(5)) # 25

# Lambda с несколькими параметрами
add = lambda a, b: a + b
print(add(3, 4))  # 7
```

### Использование с встроенными функциями
```python
numbers = [1, 2, 3, 4, 5]

# map() - применяет функцию к каждому элементу
squares = list(map(lambda x: x**2, numbers))
print(squares)  # [1, 4, 9, 16, 25]

# filter() - фильтрует элементы по условию
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]

# sorted() с ключом сортировки
words = ["яблоко", "банан", "вишня", "ананас"]
sorted_by_length = sorted(words, key=lambda x: len(x))
print(sorted_by_length)  # ['банан', 'вишня', 'яблоко', 'ананас']

students = [
    {"name": "Анна", "grade": 4.5},
    {"name": "Борис", "grade": 3.8},
    {"name": "Вера", "grade": 4.9}
]
sorted_students = sorted(students, key=lambda student: student["grade"])
print(sorted_students)
```

## Полезные встроенные функции

### Математические функции
```python
numbers = [1, 2, 3, 4, 5]

print(sum(numbers))        # 15 - сумма
print(min(numbers))        # 1 - минимум
print(max(numbers))        # 5 - максимум
print(len(numbers))        # 5 - длина

# abs() - абсолютное значение
print(abs(-10))           # 10

# round() - округление
print(round(3.14159, 2))  # 3.14

# pow() - возведение в степень
print(pow(2, 3))          # 8
```

### Функции для работы с последовательностями
```python
# enumerate() - добавляет индексы
fruits = ["яблоко", "банан", "вишня"]
for i, fruit in enumerate(fruits, start=1):
    print(f"{i}. {fruit}")

# zip() - объединяет последовательности
names = ["Анна", "Борис", "Вера"]
ages = [20, 25, 22]
for name, age in zip(names, ages):
    print(f"{name}: {age} лет")

# range() - генерация последовательностей
print(list(range(5)))         # [0, 1, 2, 3, 4]
print(list(range(2, 8, 2)))   # [2, 4, 6]
```

## Рекурсия

Рекурсия — это когда функция вызывает саму себя.

```python
def factorial(n):
    """Вычисляет факториал числа"""
    if n <= 1:  # Базовый случай
        return 1
    else:       # Рекурсивный случай
        return n * factorial(n - 1)

print(factorial(5))  # 120 (5 * 4 * 3 * 2 * 1)

def fibonacci(n):
    """Вычисляет n-е число Фибоначчи"""
    if n <= 1:
        return n
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)

# Первые 10 чисел Фибоначчи
for i in range(10):
    print(f"F({i}) = {fibonacci(i)}")
```

## Практические примеры

### Пример 1: Система управления студентами
```python
# База данных студентов
students_db = []

def add_student(name, age, subjects):
    """Добавляет студента в базу"""
    student = {
        "id": len(students_db) + 1,
        "name": name,
        "age": age,
        "subjects": subjects,
        "grades": {}
    }
    students_db.append(student)
    return student["id"]

def find_student(student_id):
    """Находит студента по ID"""
    for student in students_db:
        if student["id"] == student_id:
            return student
    return None

def add_grade(student_id, subject, grade):
    """Добавляет оценку студенту"""
    student = find_student(student_id)
    if student:
        if subject not in student["grades"]:
            student["grades"][subject] = []
        student["grades"][subject].append(grade)
        return True
    return False

def calculate_average(student_id):
    """Вычисляет средний балл студента"""
    student = find_student(student_id)
    if not student or not student["grades"]:
        return 0
    
    all_grades = []
    for grades_list in student["grades"].values():
        all_grades.extend(grades_list)
    
    return sum(all_grades) / len(all_grades) if all_grades else 0

# Тестирование системы
id1 = add_student("Анна", 20, ["математика", "физика"])
id2 = add_student("Борис", 19, ["история", "литература"])

add_grade(id1, "математика", 5)
add_grade(id1, "математика", 4)
add_grade(id1, "физика", 5)

print(f"Средний балл Анны: {calculate_average(id1):.2f}")
```

### Пример 2: Валидация данных
```python
def validate_email(email):
    """Простая валидация email"""
    if "@" not in email:
        return False, "Email должен содержать символ @"
    
    parts = email.split("@")
    if len(parts) != 2:
        return False, "Email должен содержать только один символ @"
    
    local, domain = parts
    if not local or not domain:
        return False, "Неверный формат email"
    
    if "." not in domain:
        return False, "Домен должен содержать точку"
    
    return True, "Email корректный"

def validate_phone(phone):
    """Валидация номера телефона"""
    # Убираем все символы кроме цифр
    digits = "".join(filter(str.isdigit, phone))
    
    if len(digits) == 11 and digits.startswith("7"):
        return True, "Номер телефона корректный"
    elif len(digits) == 10:
        return True, "Номер телефона корректный"
    else:
        return False, "Номер телефона должен содержать 10 или 11 цифр"

def validate_user_data(name, email, phone):
    """Комплексная валидация данных пользователя"""
    errors = []
    
    # Проверка имени
    if not name or len(name.strip()) < 2:
        errors.append("Имя должно содержать минимум 2 символа")
    
    # Проверка email
    email_valid, email_msg = validate_email(email)
    if not email_valid:
        errors.append(email_msg)
    
    # Проверка телефона
    phone_valid, phone_msg = validate_phone(phone)
    if not phone_valid:
        errors.append(phone_msg)
    
    return len(errors) == 0, errors

# Тестирование
test_cases = [
    ("Анна", "anna@example.com", "+7-999-123-45-67"),
    ("", "invalid-email", "123"),
    ("Борис", "boris@mail.ru", "8-800-555-35-35")
]

for name, email, phone in test_cases:
    is_valid, errors = validate_user_data(name, email, phone)
    print(f"\nДанные: {name}, {email}, {phone}")
    if is_valid:
        print("✅ Все данные корректны")
    else:
        print("❌ Найдены ошибки:")
        for error in errors:
            print(f"  - {error}")
```

## Резюме урока

В этом уроке вы изучили:
- ✅ Создание функций с параметрами и без них
- ✅ Значения параметров по умолчанию
- ✅ Возврат значений с помощью return
- ✅ Типы аргументов: позиционные, именованные, *args, **kwargs
- ✅ Области видимости: локальные и глобальные переменные
- ✅ Lambda-функции для коротких операций
- ✅ Встроенные функции: map, filter, sorted
- ✅ Основы рекурсии
- ✅ Практические примеры использования функций

**Следующий урок:** Классы и объектно-ориентированное программирование