## qmake

В QT есть qmake - это аналог cmake, только от QT-компании.

Если мы при создании проекта выбрали qmake - то будет файл .pro - конфиг проекта

```
QT       += core gui

greaterThan(QT_MAJOR_VERSION, 4): QT += widgets

CONFIG += c++17

# You can make your code fail to compile if it uses deprecated APIs.
# In order to do so, uncomment the following line.
#DEFINES += QT_DISABLE_DEPRECATED_BEFORE=0x060000    # disables all the APIs deprecated before Qt 6.0.0

SOURCES += \
    main.cpp \
    mainwindow.cpp

HEADERS += \
    mainwindow.h

FORMS += \
    mainwindow.ui

# Default rules for deployment.
qnx: target.path = /tmp/$${TARGET}/bin
else: unix:!android: target.path = /opt/$${TARGET}/bin
!isEmpty(target.path): INSTALLS += target
```

### Переменные из .pro файла qmake

QT список модулей qt, которые юзаются

CONFIG общие настройки проекта

DESTDIR - каталог, куда создаются скомпилированные бинарники

FORMS - список .ui файлов с описанием GUI в формате XML. Эти .ui-файлы обрабатываются
специальным uic-компилятором

HEADERS - список .h файлов проекта

RESOURCES - список файлов .qrc в проекте

SOURCES - список .cpp файлов проекта

TEMPLATE - тип проекта. Приложение, плагин или библиотека.

### Добавление QT-модулей в проект

надо в QT переменную добавить модули. Модули отделяются пробелом.

Добавим 3 модуля:

```
QT += core gui sql
```

### Добавление qt-модулей при определенном условии

```
greaterThan(QT_MAJOR_VERSION, 4): QT += widgets
```

пишем условие - например, добавить модуль widgets, если версия QT > 4.x.x

### Переменная TEMPLATE

```
TEMPLATE = lib

# or

TEMPLATE = app
```

### Иконка приложения

```
# windows
RC_ICONS = somefile.ico

# maco
ICON = somefile.icns

# для linux способ зависит от дистрибутива
```

### Комментарии в .pro-файле

как в python #

### INCLUDEPATH

можно сделать разные пути заголовочных файлов для разных платформ

```
win32:INCLUDEPATH = "C:\somefolder\win_headers"
unix:INCLUDEPATH  "/home/user/linux_headers"
```

### Можно задавать блок внутри .pro файла для определенной платформы

```
win32 {
     SOURCES += windows_code.cpp
}
```





