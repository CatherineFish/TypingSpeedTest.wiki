# Добро пожаловать на TypingSpeedTest wiki!

## Подготовка
Предлагается запускать приложение из-под виртуального окружения с помощью pipenv (гарантируется, что указаны все необходимы установки). Однако и без виртуального окружения приложение тоже будет работать.

Выполните следующие команды:
```
mkdir TestApp
cd TestApp
pip3 install pipenv
pipenv shell
git clone git@github.com:CatherineFish/TypingSpeedTest.git
cd TypingSpeedTest
pip3 install doit build babel # основные модули
pip3 install sphinx flake8 pydocstyle # дополнительные модули
doit wheel
cd ..
mkdir test_wheel
cd test_wheel
TODO
```

## Запуск
Для запуска игры на английском языке выполните:
```
LC_ALL="en_US.UTF-8" python3 -m TypingSpeedTest
```
Для запуска игры на русском языке выполните:
```
LC_ALL="ru_RU.UTF-8" python3 -m TypingSpeedTest
```
Для выхода из виртуального окружения необходимо выполнить команду:
```
exit
```
## Дополнительно
В репозитории TypingSpeedTest (а также в репозитории с исходниками) можно также выполнить:
### Запуск тестов:
```
doit test
```
В репозитории с исходниками:
```
python3 -m unittest -v
```
в __init__.py происходит тестирование 3-ёх функций: generate_text, calculate_result, calculate_cwpm. 
Проверяется правильная генерация текста (по параметрам язык, количество слов, наличие/отсутствие пунктуации), подсчёт результатов точности и скорости набора (по введённому тексту, эталонному тексту и времени набора).

Всего реализовано 20 тестов.

### Обновление и компиляция перевода:
```
TODO
```
В репозитории с исходниками (в корневой директории):
```
TODO
```

### Сборка колеса(wheel):
```
doit wheel
```
В репозитории с исходниками:
```
python3 -m build -w
```
### Сборки архива с исходниками:
```
doit sdist
```
В репозитории с исходниками:
```
python3 -m build -s
```
### Создание HTML документации и её просмотр:
```
doit html
google-chrome build/html/index.html
```
В репозитории с исходниками:
```
sphinx-build -M html doc build
google-chrome build/html/index.html
```
### Проверка стиля кода согласно flake8:
```
doit style
```
В репозитории с исходниками:
```
flake8 app
```
### Проверка стиля кода согласно pydocstyle:
```
doit docstyle
```
В репозитории с исходниками:
```
pydocstyle app
```
### Очистка всех генератов
```
doit myclean
```
В репозитории с исходниками:
```
git clean -xdf
```