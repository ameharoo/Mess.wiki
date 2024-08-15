# Getting Started with Mess

## Table of Contents

1. [Using Mess with CMake](#using-mess-with-cmake)
    - [Define Variables](#define-variables)
    - [Include Mess CMakeLists.txt](#include-mess-cmakelists-txt)
    - [Build Your Project](#build-your-project)
    - [Example](#example)
2. [Using Mess Manually](#using-mess-manually)
    - [Setup Environment](#setup-environment)
    - [Run Mess](#run-mess)


## 1. [Step-by-Step Guide for Using Mess](#step-by-step-guide-for-using-mess)

### 1.1 [Using Mess with CMake](#using-mess-with-cmake)

#### [Define Variables](#define-variables)
In your `CMakeLists.txt` file, define the following variables:
- `${MESS_DIRECTORY}`: Path to the Mess directory (e.g., `./Mess`).
- `${MESS_SOURCE}`: Path to the Mess source file (e.g., `./messages/messages.ini`).
- `${MESS_TARGET}`: Path to the output (generated) file (e.g., `./headers/messages.h`).

#### [Include Mess CMakeLists.txt](#include-mess-cmakelists-txt)
Add the following lines to your `CMakeLists.txt`:
```cmake
set(MESS_DIRECTORY "${CMAKE_SOURCE_DIR}/Mess")
set(MESS_SOURCE "./messages/messages.ini")
set(MESS_TARGET "./headers/messages.h")

include(${MESS_DIRECTORY}/CMakeLists.txt)
```

#### [Build Your Project](#build-your-project)
Ensure that `CMakeLists.txt` includes dependencies and build your project. For example:
```cmake
add_executable(cpp_example main.cpp ${MESS_TARGET})
add_dependencies(cpp_example mess)
```

#### [Example](#example)
For a complete example of using Mess with CMake, check out [this example](https://github.com/ameharoo/Mess/tree/master/examples/cpp).

### 1.2 [Using Mess Manually](#using-mess-manually)

#### [Setup Environment](#setup-environment)
In your terminal, follow these steps:
```bash
cd Mess

# Create and activate a Virtual Environment
python -m venv .venv
source .venv/bin/activate  # On Windows use .venv\Scripts\activate.bat or .venv\Scripts\Activate.ps1

# Upgrade pip and install required modules
python -m pip install --upgrade pip
pip install -r requirements
```

#### [Run Mess](#run-mess)
Use the following command to generate code:
```bash
python mess.py cpp ./output.cpp ./source.ini
```

---

[Back to: Home](Home.md) | Getting Started