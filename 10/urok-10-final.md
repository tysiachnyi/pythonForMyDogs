# Урок 10: Финальный проект и практика
**Время: 45 минут**

## Цели урока
- Применить все изученные знания в комплексном проекте
- Создать систему управления личными финансами
- Интегрировать ООП, работу с файлами, алгоритмы и обработку ошибок
- Проанализировать сложность алгоритмов в реальном проекте
- Получить навыки структурирования больших программ

## Финальный проект: Система управления личными финансами

Мы создадим полноценную систему для отслеживания доходов, расходов и анализа финансового состояния.

### Структура проекта

```
personal_finance/
├── main.py              # Главный файл программы
├── models.py            # Классы для данных
├── database.py          # Работа с файлами
├── analytics.py         # Анализ данных и алгоритмы
├── utils.py             # Вспомогательные функции
└── data/
    ├── transactions.json # База данных транзакций
    └── categories.json   # Категории доходов/расходов
```

### Шаг 1: Модели данных (models.py)

```python
# models.py
from datetime import datetime
from typing import List, Dict, Optional

class Transaction:
    """Класс для представления финансовой транзакции"""
    
    def __init__(self, amount: float, category: str, description: str, 
                 transaction_type: str, date: str = None):
        self.id = self._generate_id()
        self.amount = abs(float(amount))  # Всегда положительное число
        self.category = category.strip()
        self.description = description.strip()
        self.type = transaction_type.lower()  # 'income' или 'expense'
        self.date = date or datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        
        # Валидация
        if self.type not in ['income', 'expense']:
            raise ValueError("Тип транзакции должен быть 'income' или 'expense'")
    
    def _generate_id(self):
        """Генерирует уникальный ID на основе времени"""
        return int(datetime.now().timestamp() * 1000000)
    
    def to_dict(self) -> Dict:
        """Преобразует объект в словарь для сохранения"""
        return {
            'id': self.id,
            'amount': self.amount,
            'category': self.category,
            'description': self.description,
            'type': self.type,
            'date': self.date
        }
    
    @classmethod
    def from_dict(cls, data: Dict):
        """Создает объект Transaction из словаря"""
        transaction = cls(
            amount=data['amount'],
            category=data['category'],
            description=data['description'],
            transaction_type=data['type'],
            date=data['date']
        )
        transaction.id = data['id']
        return transaction
    
    def __str__(self):
        type_symbol = "+" if self.type == "income" else "-"
        return f"{self.date[:10]} | {type_symbol}{self.amount:>8.2f} | {self.category:<15} | {self.description}"
    
    def __repr__(self):
        return f"Transaction(id={self.id}, amount={self.amount}, type='{self.type}')"

class Budget:
    """Класс для управления бюджетом по категориям"""
    
    def __init__(self):
        self.limits: Dict[str, float] = {}  # Лимиты по категориям
    
    def set_limit(self, category: str, limit: float):
        """Установить лимит для категории"""
        if limit < 0:
            raise ValueError("Лимит не может быть отрицательным")
        self.limits[category] = limit
    
    def get_limit(self, category: str) -> Optional[float]:
        """Получить лимит для категории"""
        return self.limits.get(category)
    
    def remove_limit(self, category: str) -> bool:
        """Удалить лимит для категории"""
        if category in self.limits:
            del self.limits[category]
            return True
        return False
    
    def check_budget(self, category: str, spent: float) -> Dict:
        """Проверить соблюдение бюджета"""
        limit = self.get_limit(category)
        if limit is None:
            return {'status': 'no_limit', 'remaining': None, 'percentage': None}
        
        remaining = limit - spent
        percentage = (spent / limit) * 100
        
        if percentage <= 80:
            status = 'good'
        elif percentage <= 100:
            status = 'warning'
        else:
            status = 'exceeded'
        
        return {
            'status': status,
            'limit': limit,
            'spent': spent,
            'remaining': remaining,
            'percentage': percentage
        }
    
    def to_dict(self) -> Dict:
        return {'limits': self.limits}
    
    @classmethod
    def from_dict(cls, data: Dict):
        budget = cls()
        budget.limits = data.get('limits', {})
        return budget

print("✅ Модели данных созданы")
```

### Шаг 2: Работа с базой данных (database.py)

```python
# database.py
import json
import os
from typing import List, Dict, Optional
from pathlib import Path

class FileDatabase:
    """Файловая база данных для хранения финансовых данных"""
    
    def __init__(self, data_dir: str = "data"):
        self.data_dir = Path(data_dir)
        self.data_dir.mkdir(exist_ok=True)  # Создаем папку если не существует
        
        self.transactions_file = self.data_dir / "transactions.json"
        self.budget_file = self.data_dir / "budget.json"
        self.categories_file = self.data_dir / "categories.json"
    
    def save_transactions(self, transactions: List[Dict]) -> bool:
        """Сохранить транзакции в файл"""
        try:
            with open(self.transactions_file, 'w', encoding='utf-8') as file:
                json.dump(transactions, file, ensure_ascii=False, indent=2)
            return True
        except Exception as e:
            print(f"Ошибка сохранения транзакций: {e}")
            return False
    
    def load_transactions(self) -> List[Dict]:
        """Загрузить транзакции из файла"""
        try:
            if not self.transactions_file.exists():
                return []
            
            with open(self.transactions_file, 'r', encoding='utf-8') as file:
                return json.load(file)
        except json.JSONDecodeError:
            print("Ошибка: Файл транзакций поврежден")
            return []
        except Exception as e:
            print(f"Ошибка загрузки транзакций: {e}")
            return []
    
    def save_budget(self, budget_data: Dict) -> bool:
        """Сохранить настройки бюджета"""
        try:
            with open(self.budget_file, 'w', encoding='utf-8') as file:
                json.dump(budget_data, file, ensure_ascii=False, indent=2)
            return True
        except Exception as e:
            print(f"Ошибка сохранения бюджета: {e}")
            return False
    
    def load_budget(self) -> Dict:
        """Загрузить настройки бюджета"""
        try:
            if not self.budget_file.exists():
                return {'limits': {}}
            
            with open(self.budget_file, 'r', encoding='utf-8') as file:
                return json.load(file)
        except Exception as e:
            print(f"Ошибка загрузки бюджета: {e}")
            return {'limits': {}}
    
    def save_categories(self, categories: Dict) -> bool:
        """Сохранить категории"""
        try:
            with open(self.categories_file, 'w', encoding='utf-8') as file:
                json.dump(categories, file, ensure_ascii=False, indent=2)
            return True
        except Exception as e:
            print(f"Ошибка сохранения категорий: {e}")
            return False
    
    def load_categories(self) -> Dict:
        """Загрузить категории"""
        default_categories = {
            'income': ['Зарплата', 'Фриланс', 'Подарки', 'Инвестиции', 'Другое'],
            'expense': ['Продукты', 'Транспорт', 'Развлечения', 'Коммунальные', 
                       'Одежда', 'Здоровье', 'Образование', 'Другое']
        }
        
        try:
            if not self.categories_file.exists():
                self.save_categories(default_categories)
                return default_categories
            
            with open(self.categories_file, 'r', encoding='utf-8') as file:
                return json.load(file)
        except Exception as e:
            print(f"Ошибка загрузки категорий: {e}")
            return default_categories
    
    def backup_data(self, backup_dir: str = "backup") -> bool:
        """Создать резервную копию всех данных"""
        try:
            from datetime import datetime
            import shutil
            
            backup_path = Path(backup_dir)
            backup_path.mkdir(exist_ok=True)
            
            timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
            backup_subdir = backup_path / f"backup_{timestamp}"
            backup_subdir.mkdir()
            
            # Копируем все файлы данных
            for file_path in self.data_dir.glob("*.json"):
                shutil.copy2(file_path, backup_subdir)
            
            print(f"Резервная копия создана: {backup_subdir}")
            return True
            
        except Exception as e:
            print(f"Ошибка создания резервной копии: {e}")
            return False

print("✅ Система базы данных создана")
```

### Шаг 3: Аналитика и алгоритмы (analytics.py)

```python
# analytics.py
from typing import List, Dict, Tuple
from datetime import datetime, timedelta
from collections import defaultdict

class FinancialAnalyzer:
    """Класс для анализа финансовых данных и применения алгоритмов"""
    
    def __init__(self, transactions: List[Dict]):
        self.transactions = transactions
    
    def get_balance(self) -> float:
        """Получить текущий баланс - O(n)"""
        balance = 0.0
        for transaction in self.transactions:
            if transaction['type'] == 'income':
                balance += transaction['amount']
            else:
                balance -= transaction['amount']
        return balance
    
    def get_total_by_type(self, transaction_type: str) -> float:
        """Получить общую сумму по типу транзакций - O(n)"""
        total = 0.0
        for transaction in self.transactions:
            if transaction['type'] == transaction_type:
                total += transaction['amount']
        return total
    
    def get_spending_by_category(self) -> Dict[str, float]:
        """Получить расходы по категориям - O(n)"""
        spending = defaultdict(float)
        for transaction in self.transactions:
            if transaction['type'] == 'expense':
                spending[transaction['category']] += transaction['amount']
        return dict(spending)
    
    def get_income_by_category(self) -> Dict[str, float]:
        """Получить доходы по категориям - O(n)"""
        income = defaultdict(float)
        for transaction in self.transactions:
            if transaction['type'] == 'income':
                income[transaction['category']] += transaction['amount']
        return dict(income)
    
    def find_largest_transactions(self, n: int = 5, transaction_type: str = None) -> List[Dict]:
        """Найти N самых больших транзакций - O(n log n) из-за сортировки"""
        filtered_transactions = self.transactions
        
        if transaction_type:
            filtered_transactions = [t for t in self.transactions 
                                   if t['type'] == transaction_type]
        
        # Сортируем по убыванию суммы
        sorted_transactions = sorted(filtered_transactions, 
                                   key=lambda x: x['amount'], 
                                   reverse=True)
        
        return sorted_transactions[:n]
    
    def search_transactions(self, query: str) -> List[Dict]:
        """Поиск транзакций по описанию или категории - O(n)"""
        query = query.lower()
        found_transactions = []
        
        for transaction in self.transactions:
            if (query in transaction['description'].lower() or 
                query in transaction['category'].lower()):
                found_transactions.append(transaction)
        
        return found_transactions
    
    def get_monthly_summary(self, year: int, month: int) -> Dict:
        """Получить сводку за месяц - O(n)"""
        monthly_transactions = []
        target_month = f"{year:04d}-{month:02d}"
        
        for transaction in self.transactions:
            if transaction['date'].startswith(target_month):
                monthly_transactions.append(transaction)
        
        # Анализ месячных данных
        monthly_income = sum(t['amount'] for t in monthly_transactions 
                           if t['type'] == 'income')
        monthly_expenses = sum(t['amount'] for t in monthly_transactions 
                             if t['type'] == 'expense')
        
        # Категории расходов
        expense_categories = defaultdict(float)
        for transaction in monthly_transactions:
            if transaction['type'] == 'expense':
                expense_categories[transaction['category']] += transaction['amount']
        
        return {
            'period': f"{year}-{month:02d}",
            'transactions_count': len(monthly_transactions),
            'total_income': monthly_income,
            'total_expenses': monthly_expenses,
            'net_result': monthly_income - monthly_expenses,
            'expense_categories': dict(expense_categories),
            'transactions': monthly_transactions
        }
    
    def detect_unusual_spending(self, threshold_multiplier: float = 2.0) -> List[Dict]:
        """Обнаружение необычных трат - алгоритм анализа аномалий"""
        if not self.transactions:
            return []
        
        # Вычисляем среднюю сумму расходов
        expenses = [t['amount'] for t in self.transactions if t['type'] == 'expense']
        if not expenses:
            return []
        
        avg_expense = sum(expenses) / len(expenses)
        threshold = avg_expense * threshold_multiplier
        
        # Находим аномально большие траты
        unusual_transactions = []
        for transaction in self.transactions:
            if (transaction['type'] == 'expense' and 
                transaction['amount'] > threshold):
                unusual_transactions.append(transaction)
        
        # Сортируем по убыванию суммы
        return sorted(unusual_transactions, key=lambda x: x['amount'], reverse=True)
    
    def predict_monthly_budget(self, category: str) -> Dict:
        """Простое прогнозирование бюджета на основе исторических данных"""
        # Получаем данные за последние 3 месяца
        now = datetime.now()
        three_months_ago = now - timedelta(days=90)
        
        recent_expenses = []
        for transaction in self.transactions:
            if transaction['type'] == 'expense' and transaction['category'] == category:
                trans_date = datetime.strptime(transaction['date'][:10], "%Y-%m-%d")
                if trans_date >= three_months_ago:
                    recent_expenses.append(transaction['amount'])
        
        if not recent_expenses:
            return {'prediction': 0, 'confidence': 'low', 'data_points': 0}
        
        # Простое прогнозирование на основе среднего
        avg_monthly = sum(recent_expenses) / max(1, len(recent_expenses) / 3)
        
        confidence = 'high' if len(recent_expenses) >= 10 else 'medium' if len(recent_expenses) >= 5 else 'low'
        
        return {
            'category': category,
            'predicted_monthly_expense': round(avg_monthly, 2),
            'confidence': confidence,
            'data_points': len(recent_expenses),
            'historical_range': {
                'min': min(recent_expenses),
                'max': max(recent_expenses),
                'avg': round(sum(recent_expenses) / len(recent_expenses), 2)
            }
        }
    
    def generate_insights(self) -> List[str]:
        """Генерировать полезные инсайты на основе данных - комплексный анализ"""
        insights = []
        
        if not self.transactions:
            insights.append("📊 Пока нет данных для анализа. Добавьте несколько транзакций.")
            return insights
        
        # Анализ баланса
        balance = self.get_balance()
        if balance > 0:
            insights.append(f"💰 Ваш текущий баланс положительный: {balance:.2f} руб.")
        else:
            insights.append(f"⚠️  Ваш баланс отрицательный: {balance:.2f} руб.")
        
        # Анализ расходов по категориям
        spending_by_category = self.get_spending_by_category()
        if spending_by_category:
            max_category = max(spending_by_category.items(), key=lambda x: x[1])
            insights.append(f"🏆 Больше всего тратите на '{max_category[0]}': {max_category[1]:.2f} руб.")
        
        # Анализ крупных трат
        large_expenses = self.find_largest_transactions(3, 'expense')
        if large_expenses:
            largest = large_expenses[0]
            insights.append(f"💸 Самая крупная трата: {largest['amount']:.2f} руб. на '{largest['category']}'")
        
        # Поиск аномалий
        unusual = self.detect_unusual_spending()
        if unusual:
            insights.append(f"🔍 Обнаружено {len(unusual)} необычно крупных трат")
        
        # Анализ активности
        total_transactions = len(self.transactions)
        if total_transactions > 50:
            insights.append("📈 У вас много транзакций - хорошая финансовая дисциплина!")
        elif total_transactions < 10:
            insights.append("📝 Мало данных для анализа. Добавьте больше транзакций.")
        
        return insights

print("✅ Система аналитики создана")
```

### Шаг 4: Вспомогательные функции (utils.py)

```python
# utils.py
import re
from datetime import datetime
from typing import Optional

class InputValidator:
    """Класс для валидации пользовательского ввода"""
    
    @staticmethod
    def validate_amount(amount_str: str) -> Optional[float]:
        """Валидация суммы"""
        try:
            # Убираем пробелы и заменяем запятую на точку
            cleaned = amount_str.replace(' ', '').replace(',', '.')
            amount = float(cleaned)
            
            if amount <= 0:
                print("❌ Сумма должна быть положительной")
                return None
            
            if amount > 1000000:
                print("❌ Сумма слишком большая (максимум 1,000,000)")
                return None
            
            return amount
            
        except ValueError:
            print("❌ Неверный формат суммы. Используйте числа (например: 1500 или 1500.50)")
            return None
    
    @staticmethod
    def validate_date(date_str: str) -> Optional[str]:
        """Валидация даты в формате YYYY-MM-DD"""
        if not date_str.strip():
            return datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        
        try:
            # Пробуем разные форматы
            formats = ["%Y-%m-%d", "%d.%m.%Y", "%d/%m/%Y", "%d-%m-%Y"]
            
            for fmt in formats:
                try:
                    parsed_date = datetime.strptime(date_str.strip(), fmt)
                    return parsed_date.strftime("%Y-%m-%d %H:%M:%S")
                except ValueError:
                    continue
            
            print("❌ Неверный формат даты. Используйте: YYYY-MM-DD, DD.MM.YYYY или DD/MM/YYYY")
            return None
            
        except Exception:
            print("❌ Ошибка обработки даты")
            return None
    
    @staticmethod
    def validate_category(category: str, available_categories: list) -> Optional[str]:
        """Валидация категории"""
        category = category.strip()
        
        if not category:
            print("❌ Категория не может быть пустой")
            return None
        
        if len(category) > 50:
            print("❌ Название категории слишком длинное (максимум 50 символов)")
            return None
        
        # Проверяем есть ли такая категория (регистронезависимо)
        for cat in available_categories:
            if cat.lower() == category.lower():
                return cat
        
        # Категории нет в списке, предлагаем добавить
        print(f"⚠️  Категория '{category}' не найдена в списке")
        return category

class Formatter:
    """Класс для форматирования вывода"""
    
    @staticmethod
    def format_money(amount: float) -> str:
        """Форматирование денежной суммы"""
        return f"{amount:,.2f}".replace(',', ' ')
    
    @staticmethod
    def format_date(date_str: str) -> str:
        """Форматирование даты для отображения"""
        try:
            dt = datetime.strptime(date_str[:19], "%Y-%m-%d %H:%M:%S")
            return dt.strftime("%d.%m.%Y")
        except ValueError:
            return date_str[:10]
    
    @staticmethod
    def create_table(headers: list, rows: list, title: str = None) -> str:
        """Создание таблицы для консольного вывода"""
        if not rows:
            return "Нет данных для отображения"
        
        # Вычисляем ширину колонок
        col_widths = []
        for i, header in enumerate(headers):
            max_width = len(str(header))
            for row in rows:
                if i < len(row):
                    max_width = max(max_width, len(str(row[i])))
            col_widths.append(max_width + 2)
        
        # Создаем таблицу
        result = []
        
        if title:
            total_width = sum(col_widths) + len(headers) - 1
            result.append("=" * total_width)
            result.append(title.center(total_width))
            result.append("=" * total_width)
        
        # Заголовки
        header_row = "|".join(str(headers[i]).ljust(col_widths[i]) for i in range(len(headers)))
        result.append(header_row)
        result.append("-" * len(header_row))
        
        # Строки данных
        for row in rows:
            row_str = "|".join(str(row[i] if i < len(row) else "").ljust(col_widths[i]) 
                              for i in range(len(headers)))
            result.append(row_str)
        
        return "\n".join(result)
    
    @staticmethod
    def create_progress_bar(current: float, maximum: float, width: int = 20) -> str:
        """Создание прогресс-бара для бюджета"""
        if maximum <= 0:
            return "█" * width
        
        percentage = min(current / maximum, 1.0)
        filled = int(width * percentage)
        bar = "█" * filled + "░" * (width - filled)
        
        return f"|{bar}| {percentage * 100:.1f}%"

print("✅ Вспомогательные функции созданы")
```

### Шаг 5: Главная программа (main.py)

```python
# main.py
import os
import sys
from datetime import datetime
from typing import List, Optional

# Импортируем наши модули
from models import Transaction, Budget
from database import FileDatabase
from analytics import FinancialAnalyzer
from utils import InputValidator, Formatter

class PersonalFinanceApp:
    """Главный класс приложения для управления личными финансами"""
    
    def __init__(self):
        self.db = FileDatabase()
        self.transactions: List[Transaction] = []
        self.budget = Budget()
        self.categories = {'income': [], 'expense': []}
        self.load_data()
    
    def load_data(self):
        """Загрузить все данные из файлов"""
        try:
            # Загружаем транзакции
            transactions_data = self.db.load_transactions()
            self.transactions = [Transaction.from_dict(data) for data in transactions_data]
            
            # Загружаем бюджет
            budget_data = self.db.load_budget()
            self.budget = Budget.from_dict(budget_data)
            
            # Загружаем категории
            self.categories = self.db.load_categories()
            
            print(f"✅ Загружено {len(self.transactions)} транзакций")
            
        except Exception as e:
            print(f"⚠️  Ошибка загрузки данных: {e}")
    
    def save_data(self):
        """Сохранить все данные в файлы"""
        try:
            # Сохраняем транзакции
            transactions_data = [t.to_dict() for t in self.transactions]
            self.db.save_transactions(transactions_data)
            
            # Сохраняем бюджет
            self.db.save_budget(self.budget.to_dict())
            
            # Сохраняем категории
            self.db.save_categories(self.categories)
            
            return True
            
        except Exception as e:
            print(f"❌ Ошибка сохранения данных: {e}")
            return False
    
    def add_transaction(self):
        """Добавить новую транзакцию"""
        print("\n=== Добавление транзакции ===")
        
        # Выбор типа транзакции
        print("Тип транзакции:")
        print("1. Доход")
        print("2. Расход")
        
        choice = input("Выберите тип (1-2): ").strip()
        if choice == '1':
            transaction_type = 'income'
            available_categories = self.categories['income']
        elif choice == '2':
            transaction_type = 'expense'
            available_categories = self.categories['expense']
        else:
            print("❌ Неверный выбор")
            return
        
        # Ввод суммы
        while True:
            amount_str = input("Введите сумму: ").strip()
            amount = InputValidator.validate_amount(amount_str)
            if amount is not None:
                break
        
        # Выбор категории
        print(f"\nДоступные категории ({transaction_type}):")
        for i, category in enumerate(available_categories, 1):
            print(f"{i}. {category}")
        
        category_input = input("Выберите категорию (номер или название): ").strip()
        
        # Определяем категорию
        if category_input.isdigit():
            cat_index = int(category_input) - 1
            if 0 <= cat_index < len(available_categories):
                category = available_categories[cat_index]
            else:
                print("❌ Неверный номер категории")
                return
        else:
            validated_category = InputValidator.validate_category(category_input, available_categories)
            if validated_category is None:
                return
            category = validated_category
            
            # Добавляем новую категорию если её не было
            if category not in available_categories:
                available_categories.append(category)
        
        # Описание
        description = input("Описание (необязательно): ").strip()
        if not description:
            description = f"{transaction_type.title()} - {category}"
        
        # Дата
        date_input = input("Дата (YYYY-MM-DD, оставьте пустым для текущей): ").strip()
        date = InputValidator.validate_date(date_input)
        if date is None:
            return
        
        # Создаем транзакцию
        try:
            transaction = Transaction(amount, category, description, transaction_type, date)
            self.transactions.append(transaction)
            
            if self.save_data():
                print("✅ Транзакция добавлена успешно!")
                
                # Проверяем бюджет для расходов
                if transaction_type == 'expense':
                    self.check_budget_warning(category)
            else:
                print("⚠️  Транзакция добавлена, но не сохранена")
                
        except ValueError as e:
            print(f"❌ Ошибка создания транзакции: {e}")
    
    def check_budget_warning(self, category: str):
        """Проверить и показать предупреждение о бюджете"""
        analyzer = FinancialAnalyzer([t.to_dict() for t in self.transactions])
        spending_by_category = analyzer.get_spending_by_category()
        spent = spending_by_category.get(category, 0)
        
        budget_check = self.budget.check_budget(category, spent)
        
        if budget_check['status'] == 'warning':
            print(f"⚠️  Предупреждение: потрачено {budget_check['percentage']:.1f}% бюджета на '{category}'")
        elif budget_check['status'] == 'exceeded':
            print(f"🚨 Превышен бюджет на '{category}' на {abs(budget_check['remaining']):.2f} руб!")
    
    def show_transactions(self):
        """Показать список транзакций"""
        print("\n=== Список транзакций ===")
        
        if not self.transactions:
            print("Нет транзакций для отображения")
            return
        
        # Сортируем по дате (последние сначала)
        sorted_transactions = sorted(self.transactions, 
                                   key=lambda t: t.date, 
                                   reverse=True)
        
        # Показываем последние 20 транзакций
        display_count = min(20, len(sorted_transactions))
        print(f"Показаны последние {display_count} транзакций из {len(sorted_transactions)}:")
        print()
        
        headers = ["Дата", "Тип", "Сумма", "Категория", "Описание"]
        rows = []
        
        for transaction in sorted_transactions[:display_count]:
            type_symbol = "💰" if transaction.type == "income" else "💸"
            amount_str = f"+{Formatter.format_money(transaction.amount)}" if transaction.type == "income" else f"-{Formatter.format_money(transaction.amount)}"
            
            rows.append([
                Formatter.format_date(transaction.date),
                type_symbol,
                amount_str,
                transaction.category,
                transaction.description[:30] + "..." if len(transaction.description) > 30 else transaction.description
            ])
        
        table = Formatter.create_table(headers, rows)
        print(table)
    
    def show_analytics(self):
        """Показать аналитику"""
        print("\n=== Финансовая аналитика ===")
        
        if not self.transactions:
            print("Нет данных для анализа")
            return
        
        analyzer = FinancialAnalyzer([t.to_dict() for t in self.transactions])
        
        # Основные показатели
        balance = analyzer.get_balance()
        total_income = analyzer.get_total_by_type('income')
        total_expenses = analyzer.get_total_by_type('expense')
        
        print(f"💰 Общий баланс: {Formatter.format_money(balance)} руб.")
        print(f"📈 Общий доход: {Formatter.format_money(total_income)} руб.")
        print(f"📉 Общие расходы: {Formatter.format_money(total_expenses)} руб.")
        print()
        
        # Расходы по категориям
        spending_by_category = analyzer.get_spending_by_category()
        if spending_by_category:
            print("💸 Расходы по категориям:")
            sorted_spending = sorted(spending_by_category.items(), 
                                   key=lambda x: x[1], reverse=True)
            
            for category, amount in sorted_spending:
                percentage = (amount / total_expenses) * 100 if total_expenses > 0 else 0
                print(f"  {category}: {Formatter.format_money(amount)} руб. ({percentage:.1f}%)")
            print()
        
        # Крупные транзакции
        large_transactions = analyzer.find_largest_transactions(5)
        if large_transactions:
            print("🏆 Крупнейшие транзакции:")
            for i, transaction in enumerate(large_transactions, 1):
                type_emoji = "💰" if transaction['type'] == 'income' else "💸"
                print(f"  {i}. {type_emoji} {Formatter.format_money(transaction['amount'])} - {transaction['category']}")
            print()
        
        # Инсайты
        insights = analyzer.generate_insights()
        print("🔍 Анализ и рекомендации:")
        for insight in insights:
            print(f"  {insight}")
    
    def manage_budget(self):
        """Управление бюджетом"""
        while True:
            print("\n=== Управление бюджетом ===")
            print("1. Показать текущий бюджет")
            print("2. Установить лимит для категории")
            print("3. Удалить лимит")
            print("4. Назад")
            
            choice = input("Выберите действие (1-4): ").strip()
            
            if choice == '1':
                self.show_budget_status()
            elif choice == '2':
                self.set_budget_limit()
            elif choice == '3':
                self.remove_budget_limit()
            elif choice == '4':
                break
            else:
                print("❌ Неверный выбор")
    
    def show_budget_status(self):
        """Показать статус бюджета"""
        print("\n=== Статус бюджета ===")
        
        if not self.budget.limits:
            print("Лимиты не установлены")
            return
        
        analyzer = FinancialAnalyzer([t.to_dict() for t in self.transactions])
        spending_by_category = analyzer.get_spending_by_category()
        
        headers = ["Категория", "Потрачено", "Лимит", "Остаток", "Прогресс"]
        rows = []
        
        for category, limit in self.budget.limits.items():
            spent = spending_by_category.get(category, 0)
            budget_check = self.budget.check_budget(category, spent)
            
            remaining = budget_check['remaining']
            percentage = budget_check['percentage']
            
            # Создаем прогресс-бар
            progress_bar = Formatter.create_progress_bar(spent, limit, 15)
            
            # Определяем цвет статуса
            if percentage <= 80:
                status = "🟢"
            elif percentage <= 100:
                status = "🟡"
            else:
                status = "🔴"
            
            rows.append([
                category,
                f"{Formatter.format_money(spent)} руб.",
                f"{Formatter.format_money(limit)} руб.",
                f"{remaining:.2f} руб. {status}",
                progress_bar
            ])
        
        table = Formatter.create_table(headers, rows, "Состояние бюджета")
        print(table)
    
    def set_budget_limit(self):
        """Установить лимит бюджета"""
        print("\nДоступные категории расходов:")
        expense_categories = self.categories['expense']
        for i, category in enumerate(expense_categories, 1):
            print(f"{i}. {category}")
        
        choice = input("Выберите категорию (номер или название): ").strip()
        
        # Определяем категорию
        if choice.isdigit():
            cat_index = int(choice) - 1
            if 0 <= cat_index < len(expense_categories):
                category = expense_categories[cat_index]
            else:
                print("❌ Неверный номер категории")
                return
        else:
            if choice in expense_categories:
                category = choice
            else:
                print("❌ Категория не найдена")
                return
        
        # Ввод лимита
        while True:
            limit_str = input(f"Введите месячный лимит для '{category}': ").strip()
            limit = InputValidator.validate_amount(limit_str)
            if limit is not None:
                break
        
        self.budget.set_limit(category, limit)
        
        if self.save_data():
            print(f"✅ Лимит для категории '{category}' установлен: {Formatter.format_money(limit)} руб.")
        else:
            print("⚠️  Лимит установлен, но не сохранен")
    
    def remove_budget_limit(self):
        """Удалить лимит бюджета"""
        if not self.budget.limits:
            print("Нет установленных лимитов")
            return
        
        print("\nТекущие лимиты:")
        categories_with_limits = list(self.budget.limits.keys())
        for i, category in enumerate(categories_with_limits, 1):
            limit = self.budget.limits[category]
            print(f"{i}. {category}: {Formatter.format_money(limit)} руб.")
        
        choice = input("Выберите категорию для удаления лимита (номер): ").strip()
        
        if choice.isdigit():
            cat_index = int(choice) - 1
            if 0 <= cat_index < len(categories_with_limits):
                category = categories_with_limits[cat_index]
                self.budget.remove_limit(category)
                
                if self.save_data():
                    print(f"✅ Лимит для категории '{category}' удален")
                else:
                    print("⚠️  Лимит удален, но изменения не сохранены")
            else:
                print("❌ Неверный номер")
        else:
            print("❌ Введите номер категории")
    
    def search_transactions(self):
        """Поиск транзакций"""
        print("\n=== Поиск транзакций ===")
        
        query = input("Введите запрос для поиска (описание или категория): ").strip()
        if not query:
            print("❌ Пустой запрос")
            return
        
        analyzer = FinancialAnalyzer([t.to_dict() for t in self.transactions])
        found_transactions = analyzer.search_transactions(query)
        
        if not found_transactions:
            print(f"Транзакции по запросу '{query}' не найдены")
            return
        
        print(f"Найдено {len(found_transactions)} транзакций по запросу '{query}':")
        print()
        
        headers = ["Дата", "Тип", "Сумма", "Категория", "Описание"]
        rows = []
        
        for transaction in found_transactions:
            type_symbol = "💰" if transaction['type'] == "income" else "💸"
            amount_str = f"+{Formatter.format_money(transaction['amount'])}" if transaction['type'] == "income" else f"-{Formatter.format_money(transaction['amount'])}"
            
            rows.append([
                Formatter.format_date(transaction['date']),
                type_symbol,
                amount_str,
                transaction['category'],
                transaction['description'][:40] + "..." if len(transaction['description']) > 40 else transaction['description']
            ])
        
        table = Formatter.create_table(headers, rows)
        print(table)
    
    def backup_data(self):
        """Создать резервную копию"""
        print("\n=== Создание резервной копии ===")
        
        if self.db.backup_data():
            print("✅ Резервная копия создана успешно!")
        else:
            print("❌ Ошибка создания резервной копии")
    
    def show_main_menu(self):
        """Показать главное меню"""
        print("\n" + "="*50)
        print("💰 СИСТЕМА УПРАВЛЕНИЯ ЛИЧНЫМИ ФИНАНСАМИ")
        print("="*50)
        print("1. 📝 Добавить транзакцию")
        print("2. 📊 Показать транзакции") 
        print("3. 📈 Аналитика")
        print("4. 💳 Управление бюджетом")
        print("5. 🔍 Поиск транзакций")
        print("6. 💾 Создать резервную копию")
        print("7. ❌ Выход")
        print("="*50)
    
    def run(self):
        """Главный цикл приложения"""
        print("Добро пожаловать в систему управления личными финансами!")
        
        while True:
            try:
                self.show_main_menu()
                choice = input("Выберите действие (1-7): ").strip()
                
                if choice == '1':
                    self.add_transaction()
                elif choice == '2':
                    self.show_transactions()
                elif choice == '3':
                    self.show_analytics()
                elif choice == '4':
                    self.manage_budget()
                elif choice == '5':
                    self.search_transactions()
                elif choice == '6':
                    self.backup_data()
                elif choice == '7':
                    if self.save_data():
                        print("💾 Данные сохранены. До свидания!")
                    else:
                        print("⚠️  Возможны проблемы с сохранением данных")
                    break
                else:
                    print("❌ Неверный выбор. Попробуйте еще раз.")
                
            except KeyboardInterrupt:
                print("\n\n⚠️  Программа прервана пользователем")
                if self.save_data():
                    print("💾 Данные сохранены")
                break
            except Exception as e:
                print(f"❌ Неожиданная ошибка: {e}")
                print("Программа продолжает работу...")

def main():
    """Точка входа в программу"""
    try:
        app = PersonalFinanceApp()
        app.run()
    except Exception as e:
        print(f"❌ Критическая ошибка при запуске приложения: {e}")
        return 1
    
    return 0

if __name__ == "__main__":
    exit_code = main()
    sys.exit(exit_code)
```

## Анализ сложности проекта

### Временная сложность операций:

1. **Добавление транзакции**: O(1) - константное время
2. **Показ транзакций**: O(n log n) - из-за сортировки 
3. **Расчет баланса**: O(n) - проход по всем транзакциям
4. **Поиск транзакций**: O(n) - линейный поиск
5. **Группировка по категориям**: O(n) - один проход
6. **Поиск крупнейших транзакций**: O(n log n) - сортировка

### Пространственная сложность:
- **Хранение транзакций**: O(n) - где n - количество транзакций
- **Группировка данных**: O(k) - где k - количество категорий
- **Временные структуры**: O(n) - для промежуточных вычислений

## Тестирование проекта

Создайте файл `test_project.py` для тестирования:

```python
# test_project.py
from models import Transaction, Budget
from analytics import FinancialAnalyzer
import unittest

def test_basic_functionality():
    """Быстрый тест основной функциональности"""
    
    print("=== Тестирование системы ===")
    
    # Тест создания транзакций
    t1 = Transaction(1000, "Зарплата", "Основная работа", "income")
    t2 = Transaction(500, "Продукты", "Покупки в магазине", "expense")
    t3 = Transaction(200, "Транспорт", "Проезд", "expense")
    
    print("✅ Транзакции созданы")
    
    # Тест аналитики
    transactions_data = [t.to_dict() for t in [t1, t2, t3]]
    analyzer = FinancialAnalyzer(transactions_data)
    
    balance = analyzer.get_balance()
    assert balance == 300, f"Баланс должен быть 300, получен {balance}"
    
    spending = analyzer.get_spending_by_category()
    assert spending["Продукты"] == 500, "Неверный расчет трат по категориям"
    
    print("✅ Аналитика работает корректно")
    
    # Тест бюджета
    budget = Budget()
    budget.set_limit("Продукты", 600)
    
    budget_check = budget.check_budget("Продукты", 500)
    assert budget_check['status'] == 'warning', "Неверный статус бюджета"
    
    print("✅ Система бюджета работает")
    
    print("🎉 Все тесты пройдены успешно!")

if __name__ == "__main__":
    test_basic_functionality()
```

## Запуск проекта

1. **Создайте структуру проекта** с файлами выше
2. **Запустите тест**: `python test_project.py`
3. **Запустите основную программу**: `python main.py`

## Возможные улучшения

### Для дальнейшего развития:
1. **Добавить графики** с помощью matplotlib
2. **Импорт из банковских выписок** (CSV, Excel)
3. **Уведомления о превышении бюджета**
4. **Прогнозирование расходов** с машинным обучением
5. **Веб-интерфейс** с Flask/Django
6. **Синхронизацию с облаком**

## Резюме урока и курса

### В этом проекте мы применили все изученные концепции:

#### ООП (Урок 6):
- ✅ Классы `Transaction`, `Budget`, `FinancialAnalyzer`
- ✅ Инкапсуляция данных и методов
- ✅ Наследование и полиморфизм в архитектуре

#### Big O анализ (Урок 7):
- ✅ Анализ сложности всех операций
- ✅ Выбор эффективных алгоритмов для разных задач
- ✅ Оптимизация производительности

#### Алгоритмы (Урок 8):
- ✅ Поиск транзакций - O(n)
- ✅ Сортировка по дате - O(n log n) 
- ✅ Группировка данных - O(n)
- ✅ Поиск аномалий в тратах

#### Файлы и ошибки (Урок 9):
- ✅ JSON для хранения данных
- ✅ Резервное копирование
- ✅ Полная обработка исключений
- ✅ Безопасная работа с файлами

#### Все основы Python (Уроки 1-5):
- ✅ Переменные, типы данных, операторы
- ✅ Структуры данных (списки, словари)
- ✅ Условия и циклы
- ✅ Функции и модули

## Поздравляем! 🎉

Вы успешно завершили **6-часовой курс Python** и создали полноценное приложение!

### Что вы теперь умеете:
- 💻 Программировать на Python
- 🏗️ Создавать объектно-ориентированные программы  
- 📊 Анализировать сложность алгоритмов
- 🔍 Применять алгоритмы поиска и сортировки
- 📁 Работать с файлами и обрабатывать ошибки
- 🧩 Структурировать большие проекты

### Куда двигаться дальше:
1. **Веб-разработка**: Flask, Django, FastAPI
2. **Анализ данных**: pandas, numpy, matplotlib
3. **Машинное обучение**: scikit-learn, TensorFlow
4. **Автоматизация**: selenium, requests, API
5. **Базы данных**: SQLite, PostgreSQL, MongoDB

**Удачи в изучении программирования!** 🚀