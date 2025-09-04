# Урок 4: Условные операторы и циклы
**Время: 30 минут**

## Цели урока
- Освоить условные операторы if, elif, else
- Изучить циклы for и while
- Понять операторы управления циклами
- Научиться применять циклы для решения задач

## Условные операторы

### Оператор if
```python
# Базовый синтаксис
age = 18

if age >= 18:
    print("Вы совершеннолетний")
    print("Можете голосовать")

print("Программа завершена")  # Выполнится всегда
```

### Оператор if-else
```python
weather = "солнечно"

if weather == "дождь":
    print("Берите зонт!")
else:
    print("Зонт не нужен")

# Тернарный оператор (краткая запись)
message = "Берите зонт!" if weather == "дождь" else "Зонт не нужен"
print(message)
```

### Оператор elif (else if)
```python
grade = 85

if grade >= 90:
    letter_grade = "A"
elif grade >= 80:
    letter_grade = "B"
elif grade >= 70:
    letter_grade = "C"
elif grade >= 60:
    letter_grade = "D"
else:
    letter_grade = "F"

print(f"Ваша оценка: {letter_grade}")
```

### Сложные условия
```python
age = 20
has_license = True
has_car = False

# Логические операторы: and, or, not
if age >= 18 and has_license:
    print("Можете водить машину")

if has_license and (has_car or age >= 25):
    print("Можете взять машину в аренду")

if not has_car:
    print("У вас нет машины")

# Проверка принадлежности
fruits = ["яблоко", "банан", "апельсин"]
if "банан" in fruits:
    print("Банан есть в списке")

# Проверка диапазона
score = 75
if 60 <= score < 80:
    print("Удовлетворительно")
```

### Вложенные условия
```python
weather = "солнечно"
temperature = 25

if weather == "солнечно":
    if temperature > 20:
        print("Отличная погода для прогулки!")
    else:
        print("Солнечно, но прохладно")
else:
    print("Погода не очень")
```

## Цикл while

Цикл while выполняется, пока условие истинно.

### Базовое использование
```python
# Обратный отсчет
count = 5

while count > 0:
    print(f"Осталось: {count}")
    count -= 1  # count = count - 1

print("Пуск!")
```

### Цикл с пользовательским вводом
```python
# Игра "угадай число"
import random

secret_number = random.randint(1, 10)
guess = 0

while guess != secret_number:
    guess = int(input("Угадайте число от 1 до 10: "))
    
    if guess < secret_number:
        print("Слишком маленькое!")
    elif guess > secret_number:
        print("Слишком большое!")
    else:
        print("Правильно! Поздравляю!")
```

### Бесконечный цикл и break
```python
# Простое меню
while True:
    print("\n=== Меню ===")
    print("1. Привет")
    print("2. Пока")
    print("3. Выход")
    
    choice = input("Выберите опцию: ")
    
    if choice == "1":
        print("Привет, пользователь!")
    elif choice == "2":
        print("До свидания!")
    elif choice == "3":
        print("Выход из программы")
        break  # Выйти из цикла
    else:
        print("Неверный выбор")
```

## Цикл for

Цикл for используется для перебора элементов последовательности.

### Перебор списков
```python
fruits = ["яблоко", "банан", "апельсин"]

# Перебор элементов
for fruit in fruits:
    print(f"Я люблю {fruit}")

# Перебор с индексами
for i, fruit in enumerate(fruits):
    print(f"{i+1}. {fruit}")
```

### Функция range()
```python
# range(stop) - от 0 до stop-1
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# range(start, stop) - от start до stop-1
for i in range(2, 8):
    print(i)  # 2, 3, 4, 5, 6, 7

# range(start, stop, step) - с шагом
for i in range(0, 10, 2):
    print(i)  # 0, 2, 4, 6, 8

# Обратный порядок
for i in range(10, 0, -1):
    print(i)  # 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
```

### Перебор строк
```python
word = "Python"

for letter in word:
    print(letter)  # P, y, t, h, o, n

# Перебор с индексами
for i, letter in enumerate(word):
    print(f"Позиция {i}: {letter}")
```

### Перебор словарей
```python
student = {"имя": "Анна", "возраст": 20, "курс": 2}

# Перебор ключей
for key in student:
    print(key)

# Перебор ключей и значений
for key, value in student.items():
    print(f"{key}: {value}")

# Только значения
for value in student.values():
    print(value)
```

## Операторы управления циклами

### break - выход из цикла
```python
# Поиск в списке
numbers = [1, 3, 7, 9, 2, 4, 6]
target = 7

for num in numbers:
    if num == target:
        print(f"Число {target} найдено!")
        break
    print(f"Проверяем {num}")
else:
    # Этот блок выполнится, если break не был вызван
    print(f"Число {target} не найдено")
```

### continue - пропуск итерации
```python
# Вывод только четных чисел
for i in range(1, 11):
    if i % 2 != 0:  # Если число нечетное
        continue    # Пропустить остальную часть итерации
    print(f"Четное число: {i}")
```

### pass - заглушка
```python
# Временная заглушка для будущего кода
for i in range(5):
    if i == 2:
        pass  # Пока ничего не делаем, но избегаем ошибки
    else:
        print(i)
```

## Вложенные циклы

```python
# Таблица умножения
for i in range(1, 4):
    for j in range(1, 4):
        result = i * j
        print(f"{i} × {j} = {result}")
    print("-" * 10)  # Разделитель

# Создание двумерного списка (матрицы)
matrix = []
for i in range(3):  # 3 строки
    row = []
    for j in range(4):  # 4 столбца
        row.append(i * 4 + j + 1)
    matrix.append(row)

print(matrix)  # [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]

# Красивый вывод матрицы
for row in matrix:
    for item in row:
        print(f"{item:2}", end=" ")  # :2 - ширина поля 2 символа
    print()  # Новая строка после каждой строки матрицы
```

## Практические примеры

### Пример 1: Калькулятор среднего балла
```python
grades = []

print("Введите оценки (или 'stop' для завершения):")
while True:
    input_value = input("Оценка: ")
    
    if input_value.lower() == 'stop':
        break
    
    try:
        grade = float(input_value)
        if 2 <= grade <= 5:  # Диапазон оценок
            grades.append(grade)
        else:
            print("Оценка должна быть от 2 до 5")
    except ValueError:
        print("Введите числовое значение или 'stop'")

if grades:
    average = sum(grades) / len(grades)
    print(f"\nВаши оценки: {grades}")
    print(f"Средний балл: {average:.2f}")
    
    if average >= 4.5:
        print("Отличная успеваемость!")
    elif average >= 3.5:
        print("Хорошая успеваемость")
    else:
        print("Нужно подтянуть учебу")
else:
    print("Оценки не введены")
```

### Пример 2: Поиск простых чисел
```python
def is_prime(n):
    """Проверяет, является ли число простым"""
    if n < 2:
        return False
    
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True

# Найти все простые числа до N
max_number = int(input("Найти простые числа до: "))
primes = []

for num in range(2, max_number + 1):
    if is_prime(num):
        primes.append(num)

print(f"Простые числа до {max_number}:")
for i, prime in enumerate(primes):
    print(prime, end=" ")
    if (i + 1) % 10 == 0:  # Новая строка каждые 10 чисел
        print()

print(f"\nВсего найдено: {len(primes)} простых чисел")
```

### Пример 3: Анализ текста
```python
text = input("Введите текст для анализа: ")

# Счетчики
vowels = "аеёиоуыэюяAEIOUYaeiouy"
vowel_count = 0
consonant_count = 0
word_count = 0

# Анализ символов
for char in text:
    if char.isalpha():  # Если символ - буква
        if char in vowels:
            vowel_count += 1
        else:
            consonant_count += 1

# Подсчет слов
words = text.split()
word_count = len(words)

# Вывод результатов
print(f"\n=== Анализ текста ===")
print(f"Всего символов: {len(text)}")
print(f"Гласных букв: {vowel_count}")
print(f"Согласных букв: {consonant_count}")
print(f"Слов: {word_count}")

# Самое длинное слово
if words:
    longest_word = max(words, key=len)
    print(f"Самое длинное слово: '{longest_word}' ({len(longest_word)} символов)")
```

## Практические задания

### Задание 1: Игра "Камень, ножницы, бумага"
```python
import random

def play_game():
    choices = ["камень", "ножницы", "бумага"]
    player_wins = 0
    computer_wins = 0
    
    while True:
        print(f"\nСчет - Игрок: {player_wins}, Компьютер: {computer_wins}")
        print("1. Камень")
        print("2. Ножницы") 
        print("3. Бумага")
        print("4. Выход")
        
        choice = input("Ваш выбор (1-4): ")
        
        if choice == "4":
            break
        elif choice in ["1", "2", "3"]:
            player_choice = choices[int(choice) - 1]
            computer_choice = random.choice(choices)
            
            print(f"Игрок: {player_choice}")
            print(f"Компьютер: {computer_choice}")
            
            # Определение победителя
            if player_choice == computer_choice:
                print("Ничья!")
            elif (player_choice == "камень" and computer_choice == "ножницы") or \
                 (player_choice == "ножницы" and computer_choice == "бумага") or \
                 (player_choice == "бумага" and computer_choice == "камень"):
                print("Вы победили!")
                player_wins += 1
            else:
                print("Компьютер победил!")
                computer_wins += 1
        else:
            print("Неверный выбор!")
    
    print(f"\nИтоговый счет - Игрок: {player_wins}, Компьютер: {computer_wins}")

# Запуск игры
play_game()
```

## Резюме урока

В этом уроке вы изучили:
- ✅ Условные операторы: if, elif, else
- ✅ Логические операторы: and, or, not
- ✅ Цикл while для повторения пока условие истинно
- ✅ Цикл for для перебора последовательностей
- ✅ Функцию range() для генерации числовых последовательностей
- ✅ Операторы break, continue, pass для управления циклами
- ✅ Вложенные циклы для работы с многомерными данными

**Следующий урок:** Функции и области видимости