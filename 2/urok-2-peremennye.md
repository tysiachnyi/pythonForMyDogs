# Урок 2: Переменные, типы данных и операторы
**Время: 30 минут**

## Цели урока
- Изучить переменные и правила их именования
- Понять основные типы данных в Python
- Освоить арифметические и логические операторы
- Научиться работать с пользовательским вводом

## Переменные в Python

Переменная — это имя, которое ссылается на значение в памяти компьютера.

```python
# Создание переменных
name = "Анна"
age = 25
height = 1.75
is_student = True

print("Имя:", name)
print("Возраст:", age)
print("Рост:", height)
print("Студент:", is_student)
```

### Правила именования переменных:
- ✅ Начинаются с буквы или _ (подчеркивания)
- ✅ Содержат буквы, цифры и _
- ❌ Не содержат пробелы или специальные символы
- ❌ Не являются ключевыми словами Python

```python
# Правильные имена
user_name = "Иван"
age2 = 30
_private_var = "секрет"

# Неправильные имена
# 2age = 30        # Ошибка: начинается с цифры
# user-name = "Иван"  # Ошибка: содержит дефис
# class = "математика"  # Ошибка: class - ключевое слово
```

## Основные типы данных

### 1. Целые числа (int)
```python
age = 25
temperature = -5
big_number = 1000000
```

### 2. Числа с плавающей точкой (float)
```python
pi = 3.14159
price = 99.99
temperature = -2.5
```

### 3. Строки (str)
```python
name = "Алексей"
city = 'Москва'
message = """Многострочное
сообщение"""

# Операции со строками
first_name = "Иван"
last_name = "Петров"
full_name = first_name + " " + last_name
print(full_name)  # Иван Петров
```

### 4. Логический тип (bool)
```python
is_working = True
is_finished = False
```

### Проверка типа данных
```python
age = 25
print(type(age))        # <class 'int'>

name = "Анна"
print(type(name))       # <class 'str'>

price = 19.99
print(type(price))      # <class 'float'>
```

## Преобразование типов

```python
# Строка в число
age_str = "25"
age_int = int(age_str)
print(age_int + 5)  # 30

# Число в строку
num = 42
num_str = str(num)
print("Номер: " + num_str)

# Строка в число с плавающей точкой
price_str = "19.99"
price_float = float(price_str)
print(price_float * 2)  # 39.98
```

## Арифметические операторы

```python
a = 10
b = 3

print("Сложение:", a + b)        # 13
print("Вычитание:", a - b)       # 7
print("Умножение:", a * b)       # 30
print("Деление:", a / b)         # 3.333...
print("Целочисленное деление:", a // b)  # 3
print("Остаток от деления:", a % b)      # 1
print("Возведение в степень:", a ** b)   # 1000
```

### Составные операторы присваивания
```python
x = 10
x += 5   # то же что x = x + 5, теперь x = 15
x -= 3   # то же что x = x - 3, теперь x = 12
x *= 2   # то же что x = x * 2, теперь x = 24
x /= 4   # то же что x = x / 4, теперь x = 6.0
```

## Операторы сравнения

```python
a = 10
b = 5

print(a > b)   # True - больше
print(a < b)   # False - меньше
print(a >= b)  # True - больше или равно
print(a <= b)  # False - меньше или равно
print(a == b)  # False - равно
print(a != b)  # True - не равно
```

## Логические операторы

```python
# and - логическое "И"
age = 20
has_license = True
can_drive = age >= 18 and has_license
print("Может водить:", can_drive)  # True

# or - логическое "ИЛИ"  
is_weekend = True
is_holiday = False
is_free_day = is_weekend or is_holiday
print("Свободный день:", is_free_day)  # True

# not - логическое "НЕ"
is_working = True
is_resting = not is_working
print("Отдыхает:", is_resting)  # False
```

## Пользовательский ввод

Функция `input()` позволяет получать данные от пользователя:

```python
# Ввод строки
name = input("Как вас зовут? ")
print("Привет,", name)

# Ввод числа (нужно преобразовать!)
age_str = input("Сколько вам лет? ")
age = int(age_str)
print("Вам будет", age + 1, "в следующем году")

# Можно сделать короче
age = int(input("Ваш возраст: "))
```

## Работа со строками

### Основные методы строк:
```python
text = "Python Programming"

print(text.lower())      # python programming
print(text.upper())      # PYTHON PROGRAMMING  
print(text.title())      # Python Programming
print(len(text))         # 18 (длина строки)
print(text.count("P"))   # 2 (количество букв P)
```

### Форматирование строк:
```python
name = "Анна"
age = 25

# Старый способ
message = "Меня зовут %s, мне %d лет" % (name, age)

# Современный способ (f-строки)
message = f"Меня зовут {name}, мне {age} лет"
print(message)

# Вычисления внутри f-строк
price = 100
quantity = 3
print(f"Общая сумма: {price * quantity} рублей")
```

## Практическое задание

Создайте программу `calculator.py`, которая:

1. Запрашивает у пользователя два числа
2. Выполняет все арифметические операции
3. Выводит результаты в красивом формате

```python
# Пример решения
print("=== Простой калькулятор ===")

# Ввод данных
num1 = float(input("Введите первое число: "))
num2 = float(input("Введите второе число: "))

# Вычисления
addition = num1 + num2
subtraction = num1 - num2
multiplication = num1 * num2
division = num1 / num2 if num2 != 0 else "Деление на ноль!"

# Вывод результатов
print(f"\n=== Результаты ===")
print(f"{num1} + {num2} = {addition}")
print(f"{num1} - {num2} = {subtraction}")
print(f"{num1} × {num2} = {multiplication}")
print(f"{num1} ÷ {num2} = {division}")
```

## Дополнительное задание

Создайте программу `profile.py`, которая:
1. Запрашивает имя, возраст и любимый цвет
2. Вычисляет год рождения
3. Проверяет, является ли пользователь совершеннолетним
4. Выводит профиль пользователя

```python
# Пример решения
import datetime

print("=== Создание профиля ===")

name = input("Ваше имя: ")
age = int(input("Ваш возраст: "))
color = input("Любимый цвет: ")

current_year = datetime.datetime.now().year
birth_year = current_year - age
is_adult = age >= 18

print(f"\n=== Ваш профиль ===")
print(f"Имя: {name}")
print(f"Возраст: {age} лет")
print(f"Год рождения: {birth_year}")
print(f"Любимый цвет: {color}")
print(f"Совершеннолетний: {'Да' if is_adult else 'Нет'}")
```

## Резюме урока

В этом уроке вы изучили:
- ✅ Как создавать и именовать переменные
- ✅ Основные типы данных: int, float, str, bool
- ✅ Преобразование между типами данных
- ✅ Арифметические, логические операторы и операторы сравнения
- ✅ Пользовательский ввод с функцией input()
- ✅ Работу со строками и их форматирование

**Следующий урок:** Структуры данных (списки, словари, кортежи)