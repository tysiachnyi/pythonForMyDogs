# Урок 6: Классы и объектно-ориентированное программирование
**Время: 30 минут**

## Цели урока
- Понять принципы объектно-ориентированного программирования (ООП)
- Научиться создавать классы и объекты
- Изучить атрибуты и методы
- Освоить инкапсуляцию и наследование
- Понять полиморфизм на базовом уровне

## Что такое ООП?

Объектно-ориентированное программирование — это подход к программированию, основанный на концепции "объектов", которые содержат данные (атрибуты) и код (методы).

### Основные принципы ООП:
- **Инкапсуляция** — объединение данных и методов в одном объекте
- **Наследование** — создание новых классов на основе существующих
- **Полиморфизм** — возможность объектов разных типов отвечать на одинаковые запросы

## Создание классов

### Базовый синтаксис
```python
class Person:
    """Класс для представления человека"""
    pass

# Создание объекта (экземпляра класса)
person1 = Person()
person2 = Person()

print(type(person1))  # <class '__main__.Person'>
print(person1 == person2)  # False - это разные объекты
```

### Атрибуты класса
```python
class Person:
    """Класс для представления человека"""
    
    # Атрибуты класса (общие для всех объектов)
    species = "Homo sapiens"
    total_count = 0

# Доступ к атрибутам класса
print(Person.species)      # Homo sapiens
print(Person.total_count)  # 0
```

### Инициализация объектов (__init__)
```python
class Person:
    """Класс для представления человека"""
    
    species = "Homo sapiens"
    total_count = 0
    
    def __init__(self, name, age):
        """Конструктор класса"""
        # Атрибуты экземпляра (индивидуальные для каждого объекта)
        self.name = name
        self.age = age
        
        # Увеличиваем счетчик людей
        Person.total_count += 1
    
    def greet(self):
        """Метод для приветствия"""
        return f"Привет! Меня зовут {self.name}, мне {self.age} лет."
    
    def have_birthday(self):
        """Метод для празднования дня рождения"""
        self.age += 1
        return f"{self.name} теперь {self.age} лет!"

# Создание объектов
person1 = Person("Анна", 25)
person2 = Person("Борис", 30)

print(person1.greet())           # Привет! Меня зовут Анна, мне 25 лет.
print(person2.greet())           # Привет! Меня зовут Борис, мне 30 лет.
print(Person.total_count)        # 2

# Вызов методов
print(person1.have_birthday())   # Анна теперь 26 лет!
print(person1.age)              # 26
```

## Методы класса

### Методы экземпляра
```python
class BankAccount:
    """Класс банковского счета"""
    
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number
        self.balance = initial_balance
        self.transaction_history = []
    
    def deposit(self, amount):
        """Внести деньги на счет"""
        if amount > 0:
            self.balance += amount
            self.transaction_history.append(f"Пополнение: +{amount}")
            return f"Пополнено на {amount}. Баланс: {self.balance}"
        else:
            return "Сумма должна быть положительной"
    
    def withdraw(self, amount):
        """Снять деньги со счета"""
        if amount > 0:
            if amount <= self.balance:
                self.balance -= amount
                self.transaction_history.append(f"Снятие: -{amount}")
                return f"Снято {amount}. Баланс: {self.balance}"
            else:
                return "Недостаточно средств"
        else:
            return "Сумма должна быть положительной"
    
    def get_balance(self):
        """Получить баланс"""
        return self.balance
    
    def get_history(self):
        """Получить историю транзакций"""
        return self.transaction_history.copy()

# Использование
account = BankAccount("123456", 1000)
print(account.deposit(500))      # Пополнено на 500. Баланс: 1500
print(account.withdraw(200))     # Снято 200. Баланс: 1300
print(account.get_balance())     # 1300
print(account.get_history())     # ['Пополнение: +500', 'Снятие: -200']
```

### Методы класса (@classmethod)
```python
class Student:
    """Класс студента"""
    
    total_students = 0
    
    def __init__(self, name, grade):
        self.name = name
        self.grade = grade
        Student.total_students += 1
    
    @classmethod
    def get_total_students(cls):
        """Метод класса для получения общего количества студентов"""
        return cls.total_students
    
    @classmethod
    def create_honor_student(cls, name):
        """Альтернативный конструктор для отличников"""
        return cls(name, 5.0)  # Создает студента с отличными оценками
    
    def __str__(self):
        """Строковое представление объекта"""
        return f"Студент {self.name}, средний балл: {self.grade}"

# Использование методов класса
student1 = Student("Анна", 4.2)
student2 = Student.create_honor_student("Борис")  # Альтернативный способ создания

print(Student.get_total_students())  # 2
print(student2)                      # Студент Борис, средний балл: 5.0
```

### Статические методы (@staticmethod)
```python
class MathUtils:
    """Класс с математическими утилитами"""
    
    @staticmethod
    def is_prime(n):
        """Проверяет, является ли число простым"""
        if n < 2:
            return False
        for i in range(2, int(n**0.5) + 1):
            if n % i == 0:
                return False
        return True
    
    @staticmethod
    def factorial(n):
        """Вычисляет факториал"""
        if n <= 1:
            return 1
        result = 1
        for i in range(2, n + 1):
            result *= i
        return result

# Использование статических методов
print(MathUtils.is_prime(17))    # True
print(MathUtils.factorial(5))    # 120

# Можно вызывать и через объект, но это не рекомендуется
utils = MathUtils()
print(utils.is_prime(15))        # False
```

## Инкапсуляция и приватные атрибуты

В Python нет истинных приватных атрибутов, но используется соглашение:
- Один подчеркивание `_attribute` — "защищенный" (для внутреннего использования)
- Два подчеркивания `__attribute` — "приватный" (name mangling)

```python
class SecureAccount:
    """Безопасный банковский счет"""
    
    def __init__(self, account_number, initial_balance=0):
        self.account_number = account_number    # Публичный атрибут
        self._balance = initial_balance         # Защищенный атрибут
        self.__pin = None                       # Приватный атрибут
    
    def set_pin(self, pin):
        """Установить PIN-код"""
        if isinstance(pin, int) and 1000 <= pin <= 9999:
            self.__pin = pin
            return "PIN установлен"
        else:
            return "PIN должен быть 4-значным числом"
    
    def verify_pin(self, pin):
        """Проверить PIN-код"""
        return self.__pin == pin
    
    def get_balance(self, pin):
        """Получить баланс только с правильным PIN"""
        if self.verify_pin(pin):
            return self._balance
        else:
            return "Неверный PIN"
    
    def deposit(self, amount, pin):
        """Пополнить счет"""
        if not self.verify_pin(pin):
            return "Неверный PIN"
        
        if amount > 0:
            self._balance += amount
            return f"Пополнено на {amount}"
        else:
            return "Сумма должна быть положительной"

# Использование
account = SecureAccount("123456", 1000)
print(account.set_pin(1234))           # PIN установлен
print(account.get_balance(1234))       # 1000
print(account.get_balance(0000))       # Неверный PIN
print(account.deposit(500, 1234))      # Пополнено на 500

# Доступ к "приватному" атрибуту (не рекомендуется!)
# print(account.__pin)                 # AttributeError
print(account._SecureAccount__pin)     # 1234 (name mangling)
```

## Наследование

Наследование позволяет создавать новые классы на основе существующих.

```python
# Базовый класс (родительский)
class Animal:
    """Базовый класс для животных"""
    
    def __init__(self, name, species):
        self.name = name
        self.species = species
        self.is_alive = True
    
    def eat(self):
        return f"{self.name} ест"
    
    def sleep(self):
        return f"{self.name} спит"
    
    def make_sound(self):
        return f"{self.name} издает звук"

# Производный класс (дочерний)
class Dog(Animal):
    """Класс собаки, наследует от Animal"""
    
    def __init__(self, name, breed):
        super().__init__(name, "Собака")  # Вызов конструктора родителя
        self.breed = breed
    
    def make_sound(self):  # Переопределение метода
        return f"{self.name} лает: Гав-гав!"
    
    def fetch(self):  # Новый метод, специфичный для собаки
        return f"{self.name} приносит мяч"

class Cat(Animal):
    """Класс кошки, наследует от Animal"""
    
    def __init__(self, name, color):
        super().__init__(name, "Кошка")
        self.color = color
    
    def make_sound(self):  # Переопределение метода
        return f"{self.name} мяукает: Мяу!"
    
    def climb(self):  # Новый метод для кошки
        return f"{self.name} лазает по дереву"

# Использование наследования
dog = Dog("Шарик", "Лабрадор")
cat = Cat("Мурка", "Рыжая")

print(dog.eat())           # Шарик ест (унаследованный метод)
print(dog.make_sound())    # Шарик лает: Гав-гав! (переопределенный)
print(dog.fetch())         # Шарик приносит мяч (новый метод)

print(cat.sleep())         # Мурка спит (унаследованный метод)  
print(cat.make_sound())    # Мурка мяукает: Мяу! (переопределенный)
print(cat.climb())         # Мурка лазает по дереву (новый метод)

# Проверка типов
print(isinstance(dog, Dog))     # True
print(isinstance(dog, Animal))  # True (собака - это животное)
print(isinstance(cat, Dog))     # False
```

## Полиморфизм

Полиморфизм — способность объектов разных классов отвечать на одинаковые вызовы методов.

```python
def animal_concert(animals):
    """Концерт животных - демонстрация полиморфизма"""
    print("=== Концерт начинается! ===")
    for animal in animals:
        print(animal.make_sound())  # Каждое животное издает свой звук

# Создаем разных животных
animals = [
    Dog("Рекс", "Овчарка"),
    Cat("Барсик", "Серый"), 
    Animal("Попугай", "Птица")  # Базовый класс тоже можно использовать
]

# Полиморфизм в действии
animal_concert(animals)
```

## Специальные методы (Magic Methods)

```python
class Book:
    """Класс книги с специальными методами"""
    
    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages
    
    def __str__(self):
        """Строковое представление для пользователя"""
        return f"'{self.title}' автор: {self.author}"
    
    def __repr__(self):
        """Строковое представление для разработчика"""
        return f"Book('{self.title}', '{self.author}', {self.pages})"
    
    def __len__(self):
        """Длина объекта (количество страниц)"""
        return self.pages
    
    def __eq__(self, other):
        """Сравнение на равенство"""
        if isinstance(other, Book):
            return (self.title == other.title and 
                    self.author == other.author)
        return False
    
    def __lt__(self, other):
        """Сравнение "меньше" (по количеству страниц)"""
        if isinstance(other, Book):
            return self.pages < other.pages
        return NotImplemented

# Использование специальных методов
book1 = Book("Python для начинающих", "Иван Иванов", 300)
book2 = Book("Продвинутый Python", "Петр Петров", 500)

print(str(book1))      # 'Python для начинающих' автор: Иван Иванов
print(repr(book1))     # Book('Python для начинающих', 'Иван Иванов', 300)
print(len(book1))      # 300
print(book1 == book2)  # False
print(book1 < book2)   # True (300 < 500)

# Сортировка книг по количеству страниц
books = [book2, book1, Book("Краткий справочник", "Сидоров", 100)]
sorted_books = sorted(books)
for book in sorted_books:
    print(f"{book} - {len(book)} стр.")
```

## Практический пример: Система управления библиотекой

```python
class Library:
    """Система управления библиотекой"""
    
    def __init__(self, name):
        self.name = name
        self.books = []
        self.borrowed_books = {}  # {reader_name: [books]}
    
    def add_book(self, book):
        """Добавить книгу в библиотеку"""
        self.books.append(book)
        return f"Книга '{book.title}' добавлена в библиотеку"
    
    def find_books(self, search_term):
        """Найти книги по названию или автору"""
        found_books = []
        search_term = search_term.lower()
        
        for book in self.books:
            if (search_term in book.title.lower() or 
                search_term in book.author.lower()):
                found_books.append(book)
        
        return found_books
    
    def borrow_book(self, reader_name, book_title):
        """Выдать книгу читателю"""
        # Найти книгу
        book_to_borrow = None
        for book in self.books:
            if book.title.lower() == book_title.lower():
                book_to_borrow = book
                break
        
        if not book_to_borrow:
            return f"Книга '{book_title}' не найдена"
        
        # Выдать книгу
        self.books.remove(book_to_borrow)
        
        if reader_name not in self.borrowed_books:
            self.borrowed_books[reader_name] = []
        
        self.borrowed_books[reader_name].append(book_to_borrow)
        return f"Книга '{book_title}' выдана читателю {reader_name}"
    
    def return_book(self, reader_name, book_title):
        """Вернуть книгу в библиотеку"""
        if reader_name not in self.borrowed_books:
            return f"У читателя {reader_name} нет взятых книг"
        
        # Найти книгу среди взятых
        book_to_return = None
        for book in self.borrowed_books[reader_name]:
            if book.title.lower() == book_title.lower():
                book_to_return = book
                break
        
        if not book_to_return:
            return f"Читатель {reader_name} не брал книгу '{book_title}'"
        
        # Вернуть книгу
        self.borrowed_books[reader_name].remove(book_to_return)
        self.books.append(book_to_return)
        
        return f"Книга '{book_title}' возвращена читателем {reader_name}"
    
    def get_available_books(self):
        """Получить список доступных книг"""
        return self.books.copy()
    
    def get_reader_books(self, reader_name):
        """Получить книги, взятые читателем"""
        return self.borrowed_books.get(reader_name, [])

# Тестирование системы библиотеки
library = Library("Городская библиотека")

# Добавляем книги
books = [
    Book("Python для начинающих", "Иван Иванов", 300),
    Book("Продвинутый Python", "Петр Петров", 500),  
    Book("Алгоритмы и структуры данных", "Сидоров С.С.", 400),
    Book("Веб-разработка на Python", "Иван Иванов", 350)
]

for book in books:
    print(library.add_book(book))

print(f"\nВ библиотеке {len(library.get_available_books())} книг")

# Поиск книг
found_books = library.find_books("Python")
print(f"\nНайдено книг по запросу 'Python': {len(found_books)}")
for book in found_books:
    print(f"  - {book}")

# Выдача и возврат книг
print(f"\n{library.borrow_book('Анна', 'Python для начинающих')}")
print(f"{library.borrow_book('Борис', 'Алгоритмы и структуры данных')}")

print(f"\nКниги у Анны:")
for book in library.get_reader_books('Анна'):
    print(f"  - {book}")

print(f"\nВ библиотеке осталось {len(library.get_available_books())} книг")

print(f"\n{library.return_book('Анна', 'Python для начинающих')}")
print(f"В библиотеке теперь {len(library.get_available_books())} книг")
```

## Резюме урока

В этом уроке вы изучили:
- ✅ Основные принципы ООП: инкапсуляция, наследование, полиморфизм
- ✅ Создание классов с атрибутами и методами
- ✅ Конструктор __init__ для инициализации объектов
- ✅ Методы экземпляра, класса (@classmethod) и статические (@staticmethod)
- ✅ Инкапсуляцию с "приватными" атрибутами
- ✅ Наследование и переопределение методов
- ✅ Полиморфизм для единообразной работы с объектами
- ✅ Специальные методы для настройки поведения объектов

**Следующий урок:** Big O notation и анализ сложности алгоритмов