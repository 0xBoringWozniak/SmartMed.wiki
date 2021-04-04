## Основные методы

***

### Работа с данными, введенными пользователем

В процессе прохождения пользователского сценария информация полученная от пользователя агрегируется в сериализованный словарь, хранящийся в `settings.py`. После получения данных от пользователя, обновляется соответсвующая вершина словаря. 

Также, фактически, словарь является результатом работы GUI.


Пример:
```python
#менеджером контекста открываем словарь на чтение
with open('settings.py', 'rb') as f: 
    data = pickle.load(f)
#обновляем вершину
data['MODULE_SETTINGS']['metrics'].update(self.settings)
#обновляем словарь
with open('settings.py', 'wb') as f:
    pickle.dump(data, f)`

```

***


### Организация логической компоненты окон

Связывается объект PyQt5 c методом, в котором будет реализована логика, следующим образом:

```python
def __build_buttons(self):
    #связываю кнопки pushButtonBack и pushButtonNext с методами back и next
    self.pushButtonBack.clicked.connect(self.back)
    self.pushButtonNext.clicked.connect(self.next)
    
```

Метод  `__build_buttons()` вызывается при инициализации объекта (окна).

Более подробное описание всех методов PyQt5, использующихся в GUI можно найти в [документации](https://doc.qt.io/qtforpython/).