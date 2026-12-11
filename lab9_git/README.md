### Лаба 9.Git

## Оценка 3

1. Проверил ветку на которой нахожуть - main 'git status'
![git status](img/image.png)

2. Описание команды 'git log'
![alt log](img/image-1.png)

3. Создал файл sort.c и вставил туда код функции сортировки
![sort.c](img/image-2.png)

4. Вывод 'git status'
![git status](img/image-3.png)

5. Добавил файл в область stage(add)
![stage](img/image-4.png)

6. Вывод 'git status'
![git status](img/image-5.png)

7. Коммит 'sort.c' в репозиторий
![commit sort.c](img/image-6.png)

8. Вывод 'git status'
![git status](img/image-7.png)

9. Добавил комментарий в файл первой строкой
![comment](img/image-8.png)

10. Вывод 'git status'
![git status](img/image-9.png)

11. Добавил измененный файл 'git add...'
![git add](img/image-10.png)

12. Вывод 'git status'
![git status](img/image-11.png)

13. Добавил в файл еще коммент 
![comment 2](img/image-12.png)

14. Коммит
![commit](img/image-13.png)

15. Вывод 'git status' и 'git log'
![git status](img/image-14.png)
![git log](img/image-15.png)

16. Коммит ласт изменения
![commit](img/image-16.png)
> Забыл ранее сохранить изменения в файле sort.c, исправил,все гуд

17. Пуш 'git push'

# Branches

1. Создал ветку 'mybranch' 

2. Проверил 'git branch'

3. Переключился на новую ветку 'git switch mybranch'

1-3:
![branch](img/image-18.png)

4. Вывод 'git status'
![mybranch](img/image-19.png)
>раньше была ветка main

5. Проверил,что я в ветке 'mybranch'
![mybranch](img/image-20.png)

6. Создал файл 'file.txt', который содержит мое имя
![file.txt](img/image-21.png)

7. Добавил файл + коммит
![add+commit](img/image-22.png)

8. Проверил командой 'git log --oneline --graph' что моя ветка указывает на новый коммит
![mybranch](img/image-23.png)

9. Вернулся на ветку 'main' (в задании она называется master)
![main](img/image-24.png)

10. Использовал 'git log --oneline --graph' - коммита с эfile1.txt' в списке нет, он есть только в 'mybranch'
![main](img/image-25.png)

11. Создал файл 'file2.txt' с моим именем и закоммитил его
![file2.txt](img/image-26.png)

12. Проверил, что у веток разные коммиты командой 'git log --oneline --graph --all'
![branch](img/image-29.png)

13. Назад на мою ветку 'mybranch' - 'git switch mybranch'

14. Файл 'file2.txt' пропал ![so sad](img/image-30.png)
![no file2.txt](img/image-31.png)

15. Различие между ветками
![branches](img/image-32.png)

16. Отчет есть, закоммитил и запушил 
![.](img/image-33.png)

17. Убедился,что все гуд


#### The end...