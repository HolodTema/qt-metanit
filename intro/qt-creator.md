## QT Creator 
- это IDE для разработки QT-приложений.

Вообще можно разрабатывать QT без нее, хоть в vim. Но там легче собирать и структурировать 
проект.

### Первый проект в QT creator

Create project -> QT widgets application

Class Name имя создаваемого класса приложения

Base Class - базовый класс, от которого будет унаследован класс приложения. 
Это может быть QMainWindow, QWidget, QDialog.

Header File - заголовочный файл класса приложения

Source File - .cpp файл класса приложения

Generate form - нужно ли генерить код для формы (sample GUI)

Form file - файл формы, который можно генерить.

### QT Linguist

-инструмент QT для работы приложения на нескольких языках (как strings.xml в android)

### Структура QT-проекта

HelloApp.pro - конфиг проекта

mainwindow.h mainwindow.cpp - окно приложения

main.cpp - файл с функцией main, где запускается приложение QT и создается окно mainwindow.

mainwindow.ui - xml файл с описанием GUI окна.

