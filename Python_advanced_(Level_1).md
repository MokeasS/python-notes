# 1)Углубление в Python (На примере Telegram-Ботов)

## 1.1)Как устроениа программа Telegram-бота

Структура отправки сообщения (Пользователь -> Бот)
```
1.Пользователь - отправляет сообщение: "Привет"

                    ↓

2.Telegram - Передаёт информацию программе

                    ↓

3.Обработчк сообщения - Проверяет, что именно написал пользователь

                    ↓

4.Логика программы - Определяет, какой ответ нужно отправить

                    ↓

5.Ответ пользователю - "Привет! Рад тебя видеть!"
```

Событийное программирование - программа реагирует на события (например нажатия кнопки или отправки сообщения)
Пример:
```
from datetime import datetime

def get_time():
    return datetime.now().strftime("%H:%M")

def calculator():
    try:
        num1 = float(input("Введите 1-е число: "))
        num2 = float(input("Введите 2-е число: "))
        math_operation = input("Выберите математическую операцию (+, -, *,/)").strip()
        if math_operation == "+":
            return f"{num1} + {num2} = {num1 + num2}"
        elif math_operation == "-":
            return f"{num1} - {num2} = {num1 - num2}"
        elif math_operation == "*":
            return f"{num1} * {num2} = {num1 * num2}"
        elif math_operation == "/":
            try:
                return f"{num1} / {num2} = {num1/num2}"
            except ZeroDivisionError:
                return f"Ошибка, деление на 0 невозможно!"
        else:
            return "Неизвестная математическая операция!"
    except ValueError:
        return "Ошибка, вы ввели не число!"

def handle_message(usertext):
    if usertext == "Привет":
        return "Привет! чем могу помочь?"
    elif usertext == "Как дела?":
        return "Всё отлично!"
    elif usertext == "Пока":
        return "До встречи!"
    elif usertext == "Время":
        return get_time()
    elif usertext == "Калькулятор":
        return calculator()
    else:
        return "Я пока не знаю такой команды"
    
while True:
    message = input("Ты: ").strip().capitalize()
    answer = handle_message(message)
    print("Бот:",answer)
    if message == "Пока":
        break
```
## 1.2) Модули и импорт в Python

**Модуль** - это обычный файл в Python(```.py```), в котором находятся функции, переменные и классы, которые можно использовать в других файлах

Например:
Вместо одного большого файла
```
main.py
```
Можно организовать проект так, поделив его на **МОДУЛИ**:
```
My_project/
|
|-main.py
|-calculator.py
|-get_time.py
```
В модуле ```Calculator.py``` будут функции калькулятора, в модуле ```get_time.py``` - работа со временем, а ```main.py``` будет управлять программой.

**Как работает import**

import - импортирует модуль(тот же самый файл) и затем работает с функциями из этого модуля

Файл calculator.py
```
def add(a,b):
    return a + b
```

Файл main.py
```
import calculator

result = calculator.add(5,10)

print(result) # 15
```

**Три способа импорта**

3 способа как подключать содержимое модулей

Способ №1 - import
```
import calculator

print(calculator.add(5, 10))
```
Импортируем модуль целиком

Способ №2 - from ... import
```
from calculator import add

print(add(5, 10))
```
Импортируем из модуля ```calculator``` функцию ```add```

Способ №3 - import ... as
```
import calculator as calc

print(calc.add(5, 10))
```
Дали модулю короткое имя ```calc```, нужно это если у модуля очень длинное название

## 1.3)Пакеты Python

**Пакет** -  способ объединить несколько модулей в общую структуру, обычно с помощью папки

**__init__.py** - специальный файл, который используется при создании пакетов в Python

Структура будет выглядеть так:
```
Project/
|
|--main.py
|--utils #Пакет
    |--__init__.py #спец файл
    |--calculator.py #-модуль
    |--time_utils.py #-модуль
```

Файл calculator.py
```
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b
```

Файл time_utils.py
```
from datetime import datetime

def get_time():
    return datetime.now().strftime("%H:%M")
```

Файл main.py
```
from utils.calculator import add,multiply
from utils.time_utils import get_time

print(f"Сумма = {add(10,20)}")
print(f"Умножение = {multiply(5,5)}")
print(f"Время = {get_time()}")
```

Новый способ импорта ```from package.calculator import add, multiply```

Где:

```package``` - пакет

```calculator``` - модуль, внутри пакета

```add, multiply``` - импортируемые функции

## 1.4) Как Python ищет модули и почему возникает ```ModuleNotFoundError```

**Что такое ```sys.path```**

```sys.path``` - список директорий, которые Python использует при поиске модулей
```
import sys
print(sys.path)
```
Выполнив этот код, ты увидишь список путей, в которых Python ищет модулей.

**Что такое ```ModuleNotFoundError```**

Представим, что у тебя есть такая структура:
```
MyProject/
│
├── main.py
│
└── utils/
    ├── __init__.py
    └── calculator.py
```
В ```main.py``` ты пишешь:
```
from utils.calculator import add
```

Но случайно называешь файл:
```calculater.py```

Python пытается найти ```calculator.py```, но не находит его.

В результате появляется ошибка:
```
ModuleNotFoundError:
No module named 'utils.calculator'
```
То есть Python сообщает: «Я не могу найти указанный модуль».

**5 распространённых ошибок**

1 - Неправильное название файла

2 - Неправильный путь импорта

3 - Запуск программы не из той дериктории

4 - Отсутствует нужная библиотека

5 - Опечатка в названии пакета или модуля

**Как самостоятельно искать ошибку**
```
import sys
import os

print("Рабочая директория:")
print(os.getcwd())

print("Пути поиска модулей:")
print(sys.path)
```

```os.getcwd``` - показывает текущую рабочую директорию
```sys.path``` - показывает пути поиска модулей

## 1.5) ООП. Классы и объекты

**Понятия**

**ООП (Объектно-ориентированное программирование)** - подход, при котором программа строится из объектов

**Класс** - шаблон или чертёж чего-нибудь, по которому создаются объекты

**Объект** - конкретный экземпляр класса со своими значениями и характеристиками

**Метод** - та же самая функция только в классе по сути ничем не отличается от неё

**Конструктор** - ```__init__``` специальный метод, который вызывается при создании объекта и помогает задать его начальные данные, параметры или характеристики

**self** - ссылка на конкретный объект, с которым работает метод

Например *класс* машин (где есть бренд, модель, год выпуска)
```
class Car:
    def __init__(self, brand, model, year):
        self.brand = brand
        self.model = model
        self.year = year

mycar = Car("BMW","X-5", 2022)
neibhourcar = Car("Toyota", "Camry", 2024)

print(f"Моя машина: {mycar.brand, mycar.model}")
print(f"Машина соседа: {neibhourcar.brand, neibhourcar.model}")
```
Добавим метод
```
class Car:
    def __init__(self, brand, model, year):
        self.brand = brand
        self.model = model
        self.year = year
    
    def show_info(self): #Метод
        print(f"{self.brand} {self.model}, {self.year}")

mycar = Car("BMW","X-5", 2022)
neibhourcar = Car("Toyota", "Camry", 2024)

mycar.show_info()
```
## 1.6) Наследование, инкапсуляцмя
**Наследование** - класс который берёт шаблон другого класса и дополняет себе характеристики
```
class Transport:
    brand = None
    color = None
    horse_power = 0
    def __init__(self,brand,color,horse_power):
        self.brand = brand
        self.color = color
        self.horse_power = horse_power
    
class Truck(Transport):
    weight = 0
    def __init__(self,weight,brand,color,horse_power):
        power(Truck, self) __init__(brand,color,horse_power)

```
```super()``` - инструмент для работы с наследованием, позволяет удобно передать параметры от родителя(```Transport```) к сыну (```Truck```)

**Инкапсуляция** - принцип организации класса, позволяющий скрывать внутренние детали и контролировать работу с данными через методы. 

**Три варианта атрибутов в Python**

1 - публичный атрибут ```переменная```

2 - защищённый по соглашению ```_переменная``` (по соглашению программистов)

3 - преобразование имени атрибута ```__переменная``` если к ней обратиться будет ошибка, но это не полноценная защита


## 1.7) Enum

Enum - позволяет создать набор заранее определённых значений (так сказать КОНСТАНТ)
```
from enum import Enum

class DeliveryStatus(Enum):
    WAITING = "Ожидает выдачи"
    IN_PROGRESS = "Выполняется"
    SUCCESS = "Успешно"
    ERROR = "Ошибка"
```

**Обращение к значениям ENUM**

1) обычный
```
print(DeliveryStatus.WAITING) 
#Вывод:
DeliveryStatus.WAITING
```

2) .value - к значению внутри константы
```
print(DeliveryStatus.WAITING.value) 
#Вывод:
Ожидает выдачи
```

3) .name - к имени константы
```
print(DeliveryStatus.WAITING.name) 
#Вывод:
WAITING
```
## 1.8) Аннотации типов Type Hints

**Type Hints** — способ указывать ожидаемые типы данных переменных, параметров функций и возвращаемых значений.

1. Аннотации параметров и результата

```python
def add(a: int, b: int) -> int:
    return a + b
```

- `a: int` — ожидается целое число.
  
- `-> int` — ожидается целое число в результате.

2. Основные типы

- `int` — целое число.
  
- `float` — дробное число.
  
- `str` — строка.
  
- `bool` — логическое значение.
  
- `None` — отсутствие возвращаемого значения.

3. Коллекции

```python
names: list[str]
prices: list[float]
products: dict[int, str]
```

Можно указывать типы объектов:

```python
products: list[Product]
```

4. Дополнительные конструкции

- `int | float` — число типа int или float.
  
- `Optional[int]` — число или None.
  
- `Any` — любой тип данных.

5. Важно запомнить

- Type Hints помогают читать и проверять код.
  
- IDE может использовать их для подсказок.
  
- Сами по себе аннотации не запрещают передавать данные другого типа.
  
- Python автоматически не преобразует типы по аннотациям.

**Главное:** Type Hints делают код понятнее, помогают находить ошибки и упрощают поддержку больших проектов.

## 1.9) Декораторы

**Декоратор** - это функция, которая изменяет или расширяет функционал другой функции, не изменяя при этом код исходной функции (по сути обёртка функции)

**В Python функции являются объектами**

Это означает, что можно:

- Функцию можно присвоить переменной

- Передать в другую функцию

- Передать из другой функции

Например
```
def hello():
    print("Привет!")

message = hello

message() #Привет!
```

Создаем первый декоратор
```
def my_decorator(func):
    def wrapper():
        print("Начало выполнения функции")
        func()
        print("Конец выполнения функции")
    return wrapper
```

- my_decorator(func) — принимает другую функцию.

- wrapper() — новая функция, которая добавляет дополнительное поведение.

- func() — вызывает исходную функцию.

- return wrapper — возвращает новую функцию.

```
def my_decorator(func):
    def wrapper():
        print("Начало выполнения функции")
        func()
        print("Конец выполнения функции")
    return wrapper

def hello():
    print("Привет!")

hello = my_decorator(hello)
hello()
#Начало выполнения функции
#Привет!
#Конец выполнения функции
```
Но это можно записать проще

Вместо:
```
def hello():
  print("Привет!")
hello = my_decorator(hello)
```
Можно написать:
```
@my_decorator
def hello():
  print("Привет!")
```

**`*args` и `**kwargs`**

Вообще `*` (звёздочки) - это оператор распаковки
```
nums = [1,2,3,8,10]
print(nums)
print(*nums)
```
Вывод
```
[1, 2, 3, 8, 10] #Без звёздочки
1 2 3 8 10 #С звёздочкой *
```
Но для функций они используются для того же только:
`*` - собирает аргументы переданные в функцию, и переделывает данные в единый *КОРТЕЖ*

`**` - собирает аргументы переданные в функции в виде `delivery_status = "in_progress"`, и переделывает данные в единый *СЛОВАРЬ*

`*args` - позволяет принимать произвольное количество позиционных аргументов для функции. Позиционные аргументы, это те аргументы которые передаются в функцию последовательно то есть 
```
def items(*args)...

items("Телефон","ключи", "Бумажник", 1000)
```
где `"Телефон","ключи", "Бумажник", 1000` переданные позиционные аргументы

`**kwargs` - позволяет принимать произвольное количество именованных аргументов для функции. Здесь уже у этих аргументов есть имя то есть 
```
def phone_book(**kwargs)...

phone_book(My_friend = "89051023346", Dad = "89501234567")
```
где `My_friend = "89051023346", Dad = "89501234567"` именованные аргументы (`My_friend` - Имя аргумента, `89051023346` - Аргумент)

```
def my_decorator(func):

    def wrapper(*args, **kwargs):
        print("Начало выполнения")
        result = func(*args, **kwargs)
        print("Конец выполнения")
        return result

    return wrapper
```
