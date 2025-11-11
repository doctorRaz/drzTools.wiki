# docProps 

> [!IMPORTANT]
> Статья в процессе написания

> [!Note]
> Утилита для nanoCAD, импорт - экспорт свойств файла DWG

## Назначение

1.  
1.

## Возможности

1.  
1.  

## Твики

### 1. Пакетный режим

При необходимости изменить в нескольких файлах чертежей свойства, можно воспользоваться штатной утилитой nanoCAD `BATCHPROCESS,ПАКЕТОБР` - *Пакетная обработка файлов...*
и лиспом в одну строку

```lisp
(defun c:iif ()
  ;;import INI
  ; (setvar "FILEDIA" 0)
  (command "drz_docprops_import" "d:\\@Developers\\Programmers\\!NET\\!docProp\\test\\боевой.ini")
  ; (setvar "FILEDIA" 1)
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

1. Ком строка
