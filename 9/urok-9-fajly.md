# Урок 9: Работа с файлами и обработка ошибок
**Время: 30 минут**

## Цели урока
- Научиться читать и писать файлы в Python
- Изучить различные режимы работы с файлами
- Освоить обработку исключений (try/except)
- Понять работу с разными форматами файлов
- Изучить контекстные менеджеры (with statement)

## Работа с файлами

### Основы работы с файлами

```python
# Основные режимы открытия файлов:
# 'r' - чтение (по умолчанию)
# 'w' - запись (перезаписывает файл)
# 'a' - добавление в конец файла
# 'x' - создание нового файла (ошибка если файл существует)
# 'b' - бинарный режим (например, 'rb', 'wb')
# 't' - текстовый режим (по умолчанию)

# Создание и запись файла
def create_file_example():
    """Создание файла и запись в него"""
    
    # Способ 1: Традиционный (не рекомендуется)
    file = open("example.txt", "w", encoding="utf-8")
    file.write("Привет, мир!\n")
    file.write("Это мой первый файл на Python.\n")
    file.close()  # Важно закрыть файл!
    
    print("Файл example.txt создан")

create_file_example()
```

### Контекстные менеджеры (with statement)

Рекомендуемый способ работы с файлами:

```python
def create_file_proper():
    """Правильный способ работы с файлами"""
    
    # Способ 2: С контекстным менеджером (рекомендуется)
    with open("example_proper.txt", "w", encoding="utf-8") as file:
        file.write("Привет из контекстного менеджера!\n")
        file.write("Файл автоматически закроется после блока with.\n")
        file.write("Даже если произойдет ошибка!\n")
    
    print("Файл example_proper.txt создан с помощью with")

create_file_proper()
```

### Чтение файлов

```python
def read_file_examples():
    """Различные способы чтения файлов"""
    
    # Создаем тестовый файл
    with open("test_read.txt", "w", encoding="utf-8") as file:
        file.write("Строка 1\n")
        file.write("Строка 2\n")
        file.write("Строка 3\n")
        file.write("Последняя строка")
    
    print("=== Способы чтения файла ===")
    
    # Способ 1: Прочитать весь файл
    with open("test_read.txt", "r", encoding="utf-8") as file:
        content = file.read()
        print("Весь файл:")
        print(repr(content))  # repr() показывает специальные символы
    
    print("-" * 30)
    
    # Способ 2: Прочитать все строки в список
    with open("test_read.txt", "r", encoding="utf-8") as file:
        lines = file.readlines()
        print("Все строки в списке:")
        print(lines)
    
    print("-" * 30)
    
    # Способ 3: Читать построчно (эффективно для больших файлов)
    with open("test_read.txt", "r", encoding="utf-8") as file:
        print("Построчное чтение:")
        for line_number, line in enumerate(file, 1):
            print(f"Строка {line_number}: {line.strip()}")  # strip() убирает \n
    
    print("-" * 30)
    
    # Способ 4: Прочитать одну строку
    with open("test_read.txt", "r", encoding="utf-8") as file:
        first_line = file.readline()
        second_line = file.readline()
        print(f"Первая строка: {first_line.strip()}")
        print(f"Вторая строка: {second_line.strip()}")

read_file_examples()
```

### Режимы записи

```python
def write_modes_example():
    """Демонстрация разных режимов записи"""
    
    # Режим 'w' - перезаписывает файл
    with open("write_modes.txt", "w", encoding="utf-8") as file:
        file.write("Первая запись\n")
        file.write("Вторая запись\n")
    
    print("Создан файл с двумя строками")
    
    # Режим 'a' - добавляет в конец
    with open("write_modes.txt", "a", encoding="utf-8") as file:
        file.write("Третья запись (добавлена)\n")
        file.write("Четвертая запись (добавлена)\n")
    
    print("Добавлены еще две строки")
    
    # Читаем результат
    with open("write_modes.txt", "r", encoding="utf-8") as file:
        print("Содержимое файла:")
        print(file.read())
    
    # Режим 'w' снова - файл будет перезаписан!
    with open("write_modes.txt", "w", encoding="utf-8") as file:
        file.write("Файл перезаписан!\n")
    
    print("Файл перезаписан. Новое содержимое:")
    with open("write_modes.txt", "r", encoding="utf-8") as file:
        print(file.read())

write_modes_example()
```

## Обработка исключений

### Основы try/except

```python
def basic_exception_handling():
    """Основы обработки исключений"""
    
    print("=== Обработка исключений ===")
    
    # Пример 1: Деление на ноль
    try:
        result = 10 / 0
        print(f"Результат: {result}")
    except ZeroDivisionError:
        print("Ошибка: Нельзя делить на ноль!")
    
    # Пример 2: Неверный индекс
    numbers = [1, 2, 3]
    try:
        print(numbers[10])
    except IndexError:
        print("Ошибка: Индекс вне диапазона!")
    
    # Пример 3: Неверный тип
    try:
        result = "текст" + 5
    except TypeError:
        print("Ошибка: Нельзя складывать строку с числом!")
    
    # Пример 4: Несколько типов исключений
    user_input = "abc"
    try:
        number = int(user_input)
        result = 100 / number
        print(f"Результат: {result}")
    except ValueError:
        print("Ошибка: Введено не число!")
    except ZeroDivisionError:
        print("Ошибка: Введен ноль!")
    
    print("Программа продолжает работать после ошибок")

basic_exception_handling()
```

### Продвинутая обработка исключений

```python
def advanced_exception_handling():
    """Продвинутые возможности обработки исключений"""
    
    # Блок else и finally
    def divide_numbers(a, b):
        try:
            result = a / b
        except ZeroDivisionError as e:
            print(f"Ошибка деления: {e}")
            return None
        else:
            # Выполняется только если НЕ было исключения
            print(f"Деление прошло успешно: {a} / {b} = {result}")
            return result
        finally:
            # Выполняется ВСЕГДА (и при ошибке, и без нее)
            print(f"Завершение операции деления {a} / {b}")
    
    print("=== Тестирование деления ===")
    divide_numbers(10, 2)   # Успешно
    divide_numbers(10, 0)   # Ошибка
    
    # Получение информации об исключении
    def parse_number(text):
        try:
            return int(text)
        except ValueError as e:
            print(f"Не могу преобразовать '{text}' в число")
            print(f"Детали ошибки: {e}")
            print(f"Тип ошибки: {type(e).__name__}")
            return None
    
    print("\n=== Тестирование парсинга ===")
    parse_number("123")     # Успешно
    parse_number("abc")     # Ошибка
    
    # Перехват любых исключений
    def risky_operation():
        operations = [
            lambda: 10 / 0,                    # ZeroDivisionError
            lambda: int("не число"),           # ValueError
            lambda: [1, 2, 3][10],            # IndexError
            lambda: {"a": 1}["b"]              # KeyError
        ]
        
        for i, operation in enumerate(operations):
            try:
                result = operation()
                print(f"Операция {i}: {result}")
            except Exception as e:
                # Exception - базовый класс для всех исключений
                print(f"Операция {i} вызвала ошибку: {type(e).__name__}: {e}")
    
    print("\n=== Тестирование разных ошибок ===")
    risky_operation()

advanced_exception_handling()
```

### Работа с файлами и обработка ошибок

```python
def file_handling_with_exceptions():
    """Безопасная работа с файлами"""
    
    def safe_read_file(filename):
        """Безопасное чтение файла"""
        try:
            with open(filename, "r", encoding="utf-8") as file:
                content = file.read()
                print(f"Файл {filename} прочитан успешно")
                return content
        except FileNotFoundError:
            print(f"Ошибка: Файл {filename} не найден")
            return None
        except PermissionError:
            print(f"Ошибка: Нет прав для чтения файла {filename}")
            return None
        except UnicodeDecodeError:
            print(f"Ошибка: Не могу декодировать файл {filename}")
            return None
        except Exception as e:
            print(f"Неожиданная ошибка при чтении {filename}: {e}")
            return None
    
    def safe_write_file(filename, content):
        """Безопасная запись в файл"""
        try:
            with open(filename, "w", encoding="utf-8") as file:
                file.write(content)
                print(f"Данные записаны в файл {filename}")
                return True
        except PermissionError:
            print(f"Ошибка: Нет прав для записи в файл {filename}")
            return False
        except OSError as e:
            print(f"Ошибка файловой системы: {e}")
            return False
        except Exception as e:
            print(f"Неожиданная ошибка при записи в {filename}: {e}")
            return False
    
    # Тестирование
    print("=== Безопасная работа с файлами ===")
    
    # Попытка чтения несуществующего файла
    content = safe_read_file("несуществующий_файл.txt")
    
    # Создание и чтение файла
    if safe_write_file("test_safe.txt", "Тестовое содержимое\nВторая строка"):
        content = safe_read_file("test_safe.txt")
        if content:
            print("Содержимое файла:")
            print(content)

file_handling_with_exceptions()
```

## Практические примеры

### Пример 1: Система логирования

```python
import datetime

class SimpleLogger:
    """Простая система логирования в файл"""
    
    def __init__(self, log_file="app.log"):
        self.log_file = log_file
    
    def log(self, level, message):
        """Записать сообщение в лог"""
        timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        log_entry = f"[{timestamp}] {level}: {message}\n"
        
        try:
            with open(self.log_file, "a", encoding="utf-8") as file:
                file.write(log_entry)
        except Exception as e:
            print(f"Ошибка записи в лог: {e}")
    
    def info(self, message):
        """Информационное сообщение"""
        self.log("INFO", message)
    
    def warning(self, message):
        """Предупреждение"""
        self.log("WARNING", message)
    
    def error(self, message):
        """Ошибка"""
        self.log("ERROR", message)
    
    def read_logs(self, lines=10):
        """Прочитать последние строки лога"""
        try:
            with open(self.log_file, "r", encoding="utf-8") as file:
                all_lines = file.readlines()
                return all_lines[-lines:] if len(all_lines) >= lines else all_lines
        except FileNotFoundError:
            return []
        except Exception as e:
            print(f"Ошибка чтения лога: {e}")
            return []

# Тестирование логгера
logger = SimpleLogger("test.log")

logger.info("Приложение запущено")
logger.warning("Это предупреждение")
logger.error("Произошла ошибка")
logger.info("Приложение завершено")

print("=== Последние записи лога ===")
recent_logs = logger.read_logs(5)
for log_entry in recent_logs:
    print(log_entry.strip())
```

### Пример 2: Простая база данных в файле

```python
import json

class FileDatabase:
    """Простая база данных на основе JSON файла"""
    
    def __init__(self, db_file="database.json"):
        self.db_file = db_file
        self.data = self._load_data()
    
    def _load_data(self):
        """Загрузить данные из файла"""
        try:
            with open(self.db_file, "r", encoding="utf-8") as file:
                return json.load(file)
        except FileNotFoundError:
            # Файл не существует, создаем пустую базу
            return {}
        except json.JSONDecodeError:
            print("Ошибка: Файл базы данных поврежден")
            return {}
        except Exception as e:
            print(f"Ошибка загрузки базы данных: {e}")
            return {}
    
    def _save_data(self):
        """Сохранить данные в файл"""
        try:
            with open(self.db_file, "w", encoding="utf-8") as file:
                json.dump(self.data, file, ensure_ascii=False, indent=2)
            return True
        except Exception as e:
            print(f"Ошибка сохранения базы данных: {e}")
            return False
    
    def set(self, key, value):
        """Установить значение по ключу"""
        self.data[key] = value
        return self._save_data()
    
    def get(self, key, default=None):
        """Получить значение по ключу"""
        return self.data.get(key, default)
    
    def delete(self, key):
        """Удалить ключ"""
        if key in self.data:
            del self.data[key]
            return self._save_data()
        return False
    
    def all_keys(self):
        """Получить все ключи"""
        return list(self.data.keys())
    
    def clear(self):
        """Очистить базу данных"""
        self.data = {}
        return self._save_data()

# Тестирование базы данных
print("=== Тестирование файловой базы данных ===")

db = FileDatabase("test_db.json")

# Добавляем данные
db.set("user1", {"name": "Анна", "age": 25, "city": "Москва"})
db.set("user2", {"name": "Борис", "age": 30, "city": "СПб"})
db.set("config", {"theme": "dark", "language": "ru"})

# Читаем данные
print("Пользователь 1:", db.get("user1"))
print("Конфигурация:", db.get("config"))
print("Несуществующий ключ:", db.get("user3", "Не найден"))

# Список всех ключей
print("Все ключи:", db.all_keys())

# Создаем новую базу данных с теми же данными
db2 = FileDatabase("test_db.json")
print("Данные загружены из файла:", db2.get("user1"))
```

### Пример 3: Обработка CSV файлов

```python
def work_with_csv():
    """Работа с CSV файлами"""
    
    # Создание CSV файла
    csv_data = """Имя,Возраст,Город,Зарплата
Анна,25,Москва,50000
Борис,30,СПб,60000
Вера,28,Казань,45000
Григорий,35,Новосибирск,55000"""
    
    # Записываем CSV файл
    with open("employees.csv", "w", encoding="utf-8") as file:
        file.write(csv_data)
    
    print("CSV файл создан")
    
    # Чтение и обработка CSV файла
    def read_csv_manual(filename):
        """Ручное чтение CSV файла"""
        employees = []
        
        try:
            with open(filename, "r", encoding="utf-8") as file:
                lines = file.readlines()
                
                # Первая строка - заголовки
                headers = lines[0].strip().split(",")
                
                # Остальные строки - данные
                for line in lines[1:]:
                    values = line.strip().split(",")
                    employee = {}
                    for i, header in enumerate(headers):
                        if header in ["Возраст", "Зарплата"]:
                            employee[header] = int(values[i])
                        else:
                            employee[header] = values[i]
                    employees.append(employee)
                
                return employees
                
        except Exception as e:
            print(f"Ошибка чтения CSV: {e}")
            return []
    
    # Читаем и обрабатываем данные
    employees = read_csv_manual("employees.csv")
    
    print("\n=== Данные сотрудников ===")
    for emp in employees:
        print(f"{emp['Имя']}: {emp['Возраст']} лет, {emp['Город']}, {emp['Зарплата']} руб.")
    
    # Анализ данных
    if employees:
        avg_age = sum(emp["Возраст"] for emp in employees) / len(employees)
        avg_salary = sum(emp["Зарплата"] for emp in employees) / len(employees)
        
        print(f"\n=== Статистика ===")
        print(f"Средний возраст: {avg_age:.1f} лет")
        print(f"Средняя зарплата: {avg_salary:.0f} руб.")
        
        # Фильтрация данных
        high_earners = [emp for emp in employees if emp["Зарплата"] > 50000]
        print(f"Сотрудники с зарплатой > 50000:")
        for emp in high_earners:
            print(f"  {emp['Имя']}: {emp['Зарплата']} руб.")

work_with_csv()
```

### Пример 4: Резервное копирование файлов

```python
import shutil
import os
from datetime import datetime

def backup_system():
    """Система резервного копирования файлов"""
    
    def create_backup(source_file, backup_dir="backups"):
        """Создать резервную копию файла"""
        try:
            # Создаем директорию для бэкапов если не существует
            if not os.path.exists(backup_dir):
                os.makedirs(backup_dir)
            
            # Генерируем имя для бэкапа с временной меткой
            timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
            filename = os.path.basename(source_file)
            name, ext = os.path.splitext(filename)
            backup_filename = f"{name}_backup_{timestamp}{ext}"
            backup_path = os.path.join(backup_dir, backup_filename)
            
            # Копируем файл
            shutil.copy2(source_file, backup_path)
            print(f"Резервная копия создана: {backup_path}")
            return backup_path
            
        except FileNotFoundError:
            print(f"Ошибка: Исходный файл {source_file} не найден")
            return None
        except PermissionError:
            print("Ошибка: Недостаточно прав для создания резервной копии")
            return None
        except Exception as e:
            print(f"Ошибка создания резервной копии: {e}")
            return None
    
    def restore_from_backup(backup_file, target_path):
        """Восстановить файл из резервной копии"""
        try:
            shutil.copy2(backup_file, target_path)
            print(f"Файл восстановлен из резервной копии: {target_path}")
            return True
        except Exception as e:
            print(f"Ошибка восстановления: {e}")
            return False
    
    # Тестирование системы бэкапов
    print("=== Тестирование системы резервного копирования ===")
    
    # Создаем тестовый файл
    test_file = "important_data.txt"
    with open(test_file, "w", encoding="utf-8") as file:
        file.write("Это важные данные\n")
        file.write("Версия 1.0\n")
    
    # Создаем резервную копию
    backup_path = create_backup(test_file)
    
    # Изменяем оригинальный файл
    with open(test_file, "w", encoding="utf-8") as file:
        file.write("Данные испорчены!\n")
        file.write("Ошибка!\n")
    
    print("Оригинальный файл изменен (испорчен)")
    
    # Восстанавливаем из резервной копии
    if backup_path:
        restore_from_backup(backup_path, test_file)
        
        # Проверяем восстановленные данные
        with open(test_file, "r", encoding="utf-8") as file:
            print("Восстановленное содержимое:")
            print(file.read())

backup_system()
```

## Лучшие практики

### Рекомендации по работе с файлами:

```python
def best_practices():
    """Лучшие практики работы с файлами"""
    
    print("=== Лучшие практики ===")
    
    # 1. ВСЕГДА используйте with statement
    # ✅ Хорошо
    with open("file.txt", "w") as f:
        f.write("данные")
    
    # ❌ Плохо
    # f = open("file.txt", "w")
    # f.write("данные")
    # f.close()  # Можете забыть!
    
    # 2. Указывайте кодировку
    # ✅ Хорошо
    with open("file.txt", "r", encoding="utf-8") as f:
        content = f.read()
    
    # ❌ Может быть проблемы на разных системах
    # with open("file.txt", "r") as f:
    #     content = f.read()
    
    # 3. Обрабатывайте исключения
    # ✅ Хорошо
    try:
        with open("file.txt", "r", encoding="utf-8") as f:
            content = f.read()
    except FileNotFoundError:
        print("Файл не найден")
    except Exception as e:
        print(f"Ошибка: {e}")
    
    # 4. Проверяйте существование файлов
    import os
    
    filename = "test.txt"
    if os.path.exists(filename):
        print(f"Файл {filename} существует")
    else:
        print(f"Файл {filename} не существует")
    
    # 5. Используйте pathlib для работы с путями (современный подход)
    from pathlib import Path
    
    file_path = Path("data") / "results.txt"
    if file_path.exists():
        with file_path.open("r", encoding="utf-8") as f:
            content = f.read()

best_practices()
```

## Резюме урока

В этом уроке вы изучили:

### Работа с файлами:
- ✅ Основные режимы открытия файлов: r, w, a, x
- ✅ Контекстные менеджеры (with statement) для безопасной работы
- ✅ Различные способы чтения: read(), readlines(), построчное чтение
- ✅ Запись в файлы в разных режимах

### Обработка исключений:
- ✅ Базовая конструкция try/except
- ✅ Обработка разных типов исключений
- ✅ Блоки else и finally
- ✅ Получение информации об ошибках

### Практические навыки:
- ✅ Безопасная работа с файлами с обработкой ошибок
- ✅ Создание системы логирования
- ✅ Работа с JSON и CSV файлами
- ✅ Система резервного копирования

### Ключевые принципы:
1. **Всегда** используйте `with statement` для работы с файлами
2. **Всегда** указывайте кодировку `encoding="utf-8"`
3. **Всегда** обрабатывайте возможные исключения
4. Проверяйте существование файлов перед работой
5. Используйте специализированные библиотеки для сложных форматов

**Следующий урок:** Финальный проект и практика