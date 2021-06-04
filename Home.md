# Добро пожаловать на RoguelikeGame wiki!

## Чтобы начать играть

Склонируйте данный репозиторий:
```
git clone git@github.com:CatherineFish/RoguelikeGame.git
```
В полученной папке создайте wheel с помощью <a href="https://pydoit.org/contents.html">DoIt:
```
cd RoguelikeGame
pip install build
doit wheel
```
В результате появится "колесо" `/RoguelikeGame/dist/GameProject-0.0.1-py3-none-any.whl`, которое можно устанавливать стандартным образом:
```
pip3 install /RoguelikeGame/dist/GameProject-0.0.1-py3-none-any.whl
```

## Начало игры
Для запуска игры в установленном репозитории выполните:
```
python3 GameProject
```
## Дополнительно
Запуск тестов:
```
doit test
```
Тесты включают в себя следующие проверки:
- проверка 9 классов (Player, Wall, Door, Exit, Floor, Dark, Coin, Trap, Enemy) из модуля base.py
- проверка 1 функции self.game.read_room_file() из модуля base.py
в test_base.py:
- проверка класса Game() из модуля base.py
- проверка класса MyMenu() из модуля menu.py

Обновление и компиляция перевода:
```
doit po
#Обновите перевод в po/ru/LC_MESSAGES/game.po
doit mo 
```
Сборка колеса(wheel):
```
doit wheel
```
Сборки архива с исходниками:
```
doit sdist
```
Очистка всех генератов
```
doit myclean
```

