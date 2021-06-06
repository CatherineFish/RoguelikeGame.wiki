# Добро пожаловать на RoguelikeGame wiki!

## Чтобы начать играть

Склонируйте данный репозиторий и перейдите в создавшуюся директорию:
```
git clone git@github.com:CatherineFish/RoguelikeGame.git
cd RoguelikeGame
```
В полученной папке создайте wheel с помощью скрипта start.sh:
```
./start.sh
```
В результате появится "колесо" и уже созданная директория test_wheel (../test_wheel) c установленным модулем:
```
cd ../test_wheel
```

## Начало игры
Для запуска игры в установленном репозитории выполните:
```
python3 -m GameProject
```
## Дополнительно
В репозитории RoguelikeGame (а также в репозитории с исходниками) можно также выполнить:
### Запуск тестов:
```
doit test
```
В репозитории с исходниками:
```
python3 -m unittest -v
```
в __init__.py:
- происходит проверка 9 классов (Player(), Wall(), Door(), Exit(), Floor(), Dark(), Coin(), Trap(), Enemy()) на корректную инициализацию из модуля base.py
- происходит проверка 2 методов класса Game() – read_room_file() и new() из модуля base.py
- происходит проверка класса Game() из модуля base.py
- происходит проверка класса MyMenu() из модуля menu.py

Итого:
- реализовано 15 тестов с проверкой 11 классов и 2 методов без использования интерактивных возможностей

### Обновление и компиляция перевода:
```
doit po
#Обновите перевод в po/ru/LC_MESSAGES/game.po
doit mo 
```
В репозитории с исходниками:
```
pybabel extract -o game.pot GameProject
pybabel update -D game -d po -i game.pot
#Обновите перевод в po/ru/LC_MESSAGES/game.po
pybabel compile -D game -l ru -i po/ru/LC_MESSAGES/game.po -d GameProject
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
sphinx-build -M html source build
google-chrome build/html/index.html
```
### Проверка стиля кода согласно flake8:
```
doit style
```
В репозитории с исходниками:
```
flake8 GameProject
```
### Проверка стиля кода согласно pydocstyle:
```
pydocstyle GameProject
```
В репозитории с исходниками:
```
sphinx-build -M html source build
google-chrome build/html/index.html
```
### Очистка всех генератов
```
doit myclean
```
В репозитории с исходниками:
```
git clean -xdf
```

