#  Практическое занятие по расчёту свободной энергии #


>Цель данного занятия ознакомится с возможностями пертубации свободной энрегии. 

В этом занятии мы будем рользоваться пакетом молекулярной динамики [Gromacs](http://www.gromacs.org). Это программное обеспечение распостраняется под лицензией GPL, т.е. пользователь может скачать исходный код и свободен его изменять по своему усмотрению.

----

## Объект для практикума ##

На этом занятии Вам предлагается оценить рпзницу в энергии сольватации между этанолом и этантиолом.

> Пример запуска Gromacs в [Google Colab](https://colab.research.google.com/drive/1hb7pt6SCQQCceOR4rIfLny2lGoIJx4s1#scrollTo=rDSEu85QW2xr)


* Скачайте файлы с gitlab в рабочую директорию

* Создадим ячейку с этанолом 
```bash    
gmx editconf -f ethanol.gro -o box.gro -bt dodecahedron -d 1.2
```

* Добавим воду
```bash
gmx solvate -cp box.gro -cs -o solvated.gro -p topol.top
```
* Проведем оптимизацию системы
```
gmx grompp -f em -c solvated -p  -o em -maxwarn 1
gmx mdrun -deffnm em -v -nt 1
```
* Проведём "утряску воды":
```
gmx grompp -f equil.mdp -c em.gro -o equil.tpr
gmx mdrun -deffnm equil -v -nt 1
```

* Основной запуск
```    
gmx grompp -f fep_awh.mdp -c equil.gro -o fep_awh.tpr
gmx mdrun -deffnm fep_awh -v 
```
* Анализ
```
mkdir -p awh-data
gmx awh -quiet -s fep_awh.tpr -more -f fep_awh.edr -o awh-data/awh.xvg
```
* Постройте изменение свободной энергии в точке 800 ps, это файл awh-data/awh_t1000.xvg

```python
import matplotlib.pyplot as plt
import numpy as np

np.loadtxt(file, comments=['#', ..... 
```

* Постройте сходимость энергии во времени

* Оцените изменение friction.  Почитайте https://manual.gromacs.org/current/reference-manual/special/awh.html и сформулируйте на что надо обратить внимание. 
