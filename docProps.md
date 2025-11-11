
> [!IMPORTANT]
> Статья в процессе написания

> [!Note]
> Утилита для nanoCAD, импорт - экспорт свойств файла DWG

## Свойства DWG

### Стандартные свойства документа

|Документ|Статистика|
|---|---|
|![prop](img/standard_doc.png) |![prop](img/standard_stat.png) | 
 
так это выглядит после экспорта в \*.ini

```ini
[StandardDocProperty]
Title = Название
Subject = Тема
RevisionNumber = 1
LastSavedBy = dRz
Keywords = ключевые слова
HyperlinkBase = https://github.com/doctorRaz/drzTools/wiki/docProps
Comments = Заметки\nнесколько строк
Author = Автор

[CustomDocProperties]

```

### Пользовательские (кастомные) свойства документа

|Пользовательские|
|---|
|![prop](img/customProps.png)|


так это выглядит после экспорта в \*.ini

```ini
[StandardDocProperty]
Title = 
Subject = 
RevisionNumber = 
LastSavedBy = 
Keywords = 
HyperlinkBase = 
Comments = 
Author = 

[CustomDocProperties]
Число=12955
Кириллица=тест\nперенос
Латиница= test test
Кириллица латиница=test тестовый
Ключ\nперенос=кл\nюч
```

## Возможности

1.  
1.  

## Как пользоваться

### 1. Пакетный режим

При необходимости изменить в нескольких файлах чертежей свойства, можно воспользоваться штатной утилитой nanoCAD `BATCHPROCESS,ПАКЕТОБР` - *Пакетная обработка файлов...*
и лиспом в одну строку

Например надо в нескольких файлах изменить свойства Автор будем менять файл для импорта

``` ini
[StandardDocProperty]
Title = 
Subject = 
RevisionNumber = 
LastSavedBy = userName
Keywords = 
HyperlinkBase = 
Comments = 
Author = 

[CustomDocProperties]

```

```lisp
(defun c:iif ()
  ;;import INI
  (command "drz_docprops_import" "d:\\@Developers\\Programmers\\!NET\\!docProp\\test\\боевой.ini")
   (princ)
)
```


```lisp
(defun c:it ()
  ;;import McTable
  (command "drz_docprops_import_tbl" "реквизиты проекта")
  (princ)
)
```

### 2. Импорт из именованных таблиц nanoCAD

1.
1.

