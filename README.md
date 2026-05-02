# cpp-thread-pool
Multithreaded Task Scheduler (C++)
#

##  Описание

Реализация пула потоков с возможностью асинхронного выполнения задач.

##  Возможности

* Фиксированное количество потоков
* Очередь задач
* Безопасная синхронизация
* Graceful shutdown

##  Технологии

* C++17
* std::thread
* std::mutex
* std::condition_variable

##  Запуск

```bash
mkdir build && cd build
cmake ..
make
./scheduler
```

##  Пример

Добавление задач с выводом ID потока.
