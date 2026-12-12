# Study: рабочее место C/C++ и учебных курсов

Единое workspace для домашних заданий из книг, курсов и самостоятельных проектов.

## Стандарт и инструменты

- C++: `-std=c++26` при сборке GCC/Clang
- C: `-std=c2y` для GCC или `-std=c23` в настройках VS Code
- Сборка: CMake 3.28+, presets и Ninja
- Компилятор: MSYS2 UCRT64 GCC
- Отладка: GDB через C++ Debug Extension

GCC 15 поддерживает режим `c++26` как рабочий черновой/experimental standard. Конкретная поддержка отдельных возможностей зависит от версии компилятора.

```powershell
cmake --preset ucrt64-debug
cmake --build --preset debug
ctest --preset debug
.\build\debug\sandbox\sandbox.exe
```

## Структура

```text
Study/
├── books/                 # Задачи по главам и названиям книг
├── courses/               # Курсы Степик, Нетология и другие платформы
├── algorithms/            # Структуры данных и алгоритмы
├── optimizing-compilers/  # Оптимизирующие компиляторы
├── projects/              # Самостоятельные и курсовые проекты
├── languages/             # Эксперименты и сравнения C/C++
├── sandbox/               # Быстрые проверки и шаблон запуска
├── notes/                 # Конспекты и ссылки
└── build/                 # Генерируемые артефакты сборки
```

## Правило организации работы

Для каждой книги, курса или проекта создавайте отдельную папку в соответствующем разделе. Внутри используйте номер раздела/урока и короткое русское или английское название:

```text
courses/stepik/<курс>/<модуль>-<урок>/
books/<автор>-<книга>/chapter-01/
projects/<название-проекта>/
```

Каждая папка задания должна содержать исходники, краткий `README.md` с формулировкой и ходом решения, а при необходимости тесты.

## Tasks VS Code

- `CMake: configure debug`
- `CMake: build debug`
- `CMake: build and run sandbox`
- `CMake: test`
- `CMake: clean`

Запуск отладки: установите GDB, откройте [sandbox/main.cpp](sandbox/main.cpp) и выберите **Run and Debug → Debug sandbox (GDB)**.

Установка GDB через MSYS2:

```powershell
C:\msys64\usr\bin\bash.exe -lc "pacman -S --needed mingw-w64-ucrt-x86_64-gdb"
```
