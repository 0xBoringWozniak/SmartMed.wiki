## Интеграции 

***

###  Лоадер

Лоадер расположен в модуле `WaitingSpinnerWidget`, было имплементировано чужое open-source решение.

Работа с лоадером организована так:

```python
#лоадер на 10 секунд
self.spinner = QtWaitingSpinner(self)
        self.layout().addWidget(self.spinner)
        self.spinner.start()
        loop = QEventLoop()
        QTimer.singleShot(10000, loop.quit)
        loop.exec_()
        self.spinner.stop()

```
***

### Модуль `utils.py`

 В этот модуль стоит выносить все посторонние (вспомогательные) решения,
необходимые для организации работы GUI. Например, сюда вынесена функция `remove_if_exists`,
задача которой заключается в том, чтобы удалять данные, содержащиеся в `settings.py`, когда это это необходимо (завершение работы программы, выход пользователем из модуля в главное меню и тд).

