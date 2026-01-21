#  Практическое занятие по расчёту свободной энергии #


>Цель данного занятия ознакомится с возможностями PMF. 

В этом занятии мы будем рользоваться пакетом молекулярной динамики [Gromacs](http://www.gromacs.org). Это программное обеспечение распостраняется под лицензией GPL, т.е. пользователь может скачать исходный код и свободен его изменять по своему усмотрению.

----

## Объект для практикума ##

На этом занятии Вам исследовать поверхность свободной энергии при вращении вокруг углов psi и  phi

> Пример запуска Gromacs в [Google Colab](https://colab.research.google.com/drive/1hb7pt6SCQQCceOR4rIfLny2lGoIJx4s1#scrollTo=rDSEu85QW2xr)


* Скачайте файлы с gitlab в рабочую директорию

* Создадим ячейку с пептидом 
```bash    
gmx editconf -f conf.gro -d 1 -c -o ec
```

* Добавим воду
```bash
gmx solvate -cp ec -cs -p -o s
```
* Проведем оптимизацию системы
```
gmx grompp -f em -c s -p -o em
gmx mdrun -deffnm em -v -nt 1
```
* Проведём "утряску воды":
```
gmx grompp -f eq -c em -p -o eq
gmx mdrun -deffnm eq -v -nt 1
```

* Изучите awh.mdp там вы увидете 7 pull_group записей, это указание на группы в ndx (индекс) файле, в нашем случае одна группа один атом. Т.е. содержание index.ndx такое:
```
[ a_1 ]
1
[ a_5 ]
5
....
```


* Основной запуск
```    
gmx grompp  -f awh -c eq -p -o awh
gmx mdrun -deffnm awh -update gpu -nt 4 -v
```

* Вероятно вас сильно не утсроит скорость работы, давайте воспользуемся gromacs с cuda и плагином для метадинамки Plumed из контейнера
    * Установим singluarity , скачайте с github пакет. https://github.com/sylabs/singularity/releases/download/v3.11.5/singularity-ce_3.11.5-jammy_amd64.deb 
```
sudo dpkg -i singularity-ce_3.11.5-jammy_amd64.deb
sudo apt install -f 
```
    * Скачайте в комп. классе мой образ 
```
scp 10.23.69.10:gmx_2023_pm29.sif ~
# и сразу сделаем алиас
alias gmx='singularity run -B $(pwd) --nv /home/student/gmx_2023_pm29.sif
```
    * Можно запускать как обычно, только добавьте -update gpu в строчку с mdrun 

* Постарайтесь разобраться с параметрами в файле awh.mdp 

* Анализ
```
mkdir -p awh-data
gmx awh -quiet -s awh.tpr -more -f awh.edr -o awh-data/awh.xvg
```
* Постройте изменение   поверхность свободной энергии в точке 1400 ps, это файл awh-data/awh_t1400.xvg

```python
import matplotlib.pyplot as plt
import numpy as np

np.loadtxt(file, comments=['#', .....

bins = ..... 
E= e.reshape(*bins)
x = np.linspace(xx.min(),xx.max(),bins[0])
y = np.linspace(yy.min(),yy.max(),bins[1])
X,Y = np.meshgrid(x, y)
fig, axs = plt.subplots(1,1, .....
cs = axs.contourf(X,Y,E,levels,cmap=cm.get_cmap .....

```

* Постройте сходимость энергии во времени

* Оцените изменение friction.  Почитайте https://manual.gromacs.org/current/reference-manual/special/awh.html и сформулируйте на что надо обратить внимание. 
