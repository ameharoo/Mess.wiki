# Начало работы с Mess

## Содержание

1. [Использование Mess с CMake](#using-mess-with-cmake)
    - [Определение переменных](#define-variables)
    - [Включение CMakeLists.txt Mess](#include-mess-cmakelists-txt)
    - [Сборка вашего проекта](#build-your-project)
    - [Пример](#example)
2. [Использование Mess вручную](#using-mess-manually)
    - [Настройка окружения](#setup-environment)
    - [Запуск Mess](#run-mess)


## 1. [Руководство по использованию Mess](#step-by-step-guide-for-using-mess)

### 1.1 [Использование Mess с CMake](#using-mess-with-cmake)

#### [Определение переменных](#define-variables)
В вашем файле `CMakeLists.txt` определите следующие переменные:
- `${MESS_DIRECTORY}`: Путь к директории Mess (например, `./Mess`).
- `${MESS_SOURCE}`: Путь к исходному файлу Mess (например, `./messages/messages.ini`).
- `${MESS_TARGET}`: Путь к файлу вывода (сгенерированному) (например, `./headers/messages.h`).

#### [Включение CMakeLists.txt Mess](#include-mess-cmakelists-txt)
Добавьте следующие строки в ваш `CMakeLists.txt`:
```cmake
set(MESS_DIRECTORY "${CMAKE_SOURCE_DIR}/Mess")
set(MESS_SOURCE "./messages/messages.ini")
set(MESS_TARGET "./headers/messages.h")

include(${MESS_DIRECTORY}/CMakeLists.txt)
```

#### [Сборка вашего проекта](#build-your-project)
Убедитесь, что `CMakeLists.txt` включает зависимости и соберите ваш проект. Например:
```cmake
add_executable(cpp_example main.cpp ${MESS_TARGET})
add_dependencies(cpp_example mess)
```

#### [Пример](#example)
Для полного примера использования Mess с CMake, ознакомьтесь с [этим примером](https://github.com/ameharoo/Mess/tree/master/examples/cpp).

### 1.2 [Использование Mess вручную](#using-mess-manually)

#### [Настройка окружения](#setup-environment)
В вашем терминале выполните следующие шаги:
```bash
cd Mess

# Создайте и активируйте виртуальное окружение
python -m venv .venv
source .venv/bin/activate  # На Windows используйте .venv\Scripts\activate.bat или .venv\Scripts\Activate.ps1

# Обновите pip и установите необходимые модули
python -m pip install --upgrade pip
pip install -r requirements
```

#### [Запуск Mess](#run-mess)
Используйте следующую команду для генерации кода:
```bash
python mess.py cpp ./output.cpp ./source.ini
```

---

[Вернуться к: Главная](Home-RU.md) | Начало работы