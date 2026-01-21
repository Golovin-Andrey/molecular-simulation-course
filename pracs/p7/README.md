#  Практическое занятие по молекулярной динамике. #


>Цель данного занятия ознакомится с возможностями моделирования молекулярной динамики. 

В этом занятии мы будем рользоваться пакетом молекулярной динамики [Gromacs](http://www.gromacs.org). Это программное обеспечение распостраняется под лицензией GPL, т.е. пользователь может скачать исходный код и свободен его изменять по своему усмотрению.

----

## Установка Docker и Gromacs ##

- Наша задача установить Gromacs с поддержкой GPU. Это можно сделать нативно, но более универсальный вариант с помощью Docker

``` bash
sudo apt update
sudo apt  install docker.io  curl
```

- Добавим репозитории NVIDIA (формально это может быть проблемой из-за санкций)
``` bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

- Установим NVIDIA Container Toolkit
``` bash
sudo apt update
sudo apt install -y nvidia-container-toolkit
sudo systemctl restart docker
```

- Скачайте Dockerfile
```
wget https://raw.githubusercontent.com/Golovin-Andrey/DockerFiles/refs/heads/main/gmx2022.5-plumed29-torch.dockerfile
```
> Верорятно будет ошибка, перед `RUN apt update` удалите в образе репозиторий для CUDA:
`RUN rm /etc/apt/sources.list.d/cuda*`

- Создайте новый контейнер и попробуйте запустить из него gmx
> Что бы не собирать и не запускать через sudo, надо добавить пользователя в группу docker в файле /etc/group . Изменения вступят в силу после выхода из учетной записи (logout)
```
docker:x:139:student
```
- Создайте alias gmx для запуска Gromacs из контейнера

## Общие положения ##


- Типы файлов:

   - gro - файл с координатами системы.
   - top - файл с описанием ковалентных  и нековалентных взаимодействий в молекулах.
   - mdp - файл с описанием параметров для работы молеклярно-механического движка.
   - tpr - файл для молеклярно-механического движка по сути есть объединение gro, top и mdp.
   - trr, xtc - файл с координатами после рассчёта.

----

### Основные программы из пакета, которые будут использованны на занятии:###

Программы запускаются в командной строке Linux, флаги запуска программ начинаются с -, например -f.
Как правило после флага следует либо имя файла либо значение параметра. Смотрите примеры ниже.

   - editconf - манипуляция форматом координат и самими координатами. Пример:

        gmx editconf -f my.gro -o my.pdb

   - solvate - наполнение ячейки растворителем.Пример:

        gmx solvate -cp my.gro -cs mysolvent.gro -p my.top -o my_solvated.gro

   - genion - утилита для замены n молекул растворителя на ионы.

        gmx genion -s my.tpr -np 10 -p my.top -o my_ions.gro 
        #-np это добавить 10 положительно заряженых ионов
        #или прочитайте про флажки -conc -neutral

   - grompp - объединение и проверка gro, top и mdp в tpr.

        gmx grompp -f my.mdp -c my.gro -p my.top

   - mdrun - молеклярно-механический движок. На входе принимает tpr файл.

        mdrun -deffnm my.tpr 
        # здесь параметр -deffnm означает, что выходные файлы будут называться как и входной файл, только с другими расщирениями





## Объекты для практикума ##

На этом занятии Вам предлагается 4 различные систем для моделирования. Перейдите по ссылке для подробных инструкций по выполнению каждого [задания](https://vsb.fbb.msu.ru/share/golovin/teach/mm-prac2.html).

> Внимание выполнить надо только одно задание на Ваш выбор 
> Пример запуска Gromacs в [Google Colab](https://colab.research.google.com/drive/1hb7pt6SCQQCceOR4rIfLny2lGoIJx4s1#scrollTo=rDSEu85QW2xr)




   - "Моделирование самосборки липидного бислоя из случайной стартовой конформации."
   - "Моделирование поведения ДНК в формамиде."
   - "Моделирование перехода А-формы ДНК в В-форму в воде."
   - "Моделирование поведения короткого пептида в формамиде."

Файлы лежат [тут](https://drive.google.com/drive/folders/1zgZVOjPJbiDOCSghMlpPvK3vp1-h_8FK?usp=sharing)



## Анализ результатов ##
 
Пакет программ Gromacs предоставляет [много](http://www.gromacs.org/Documentation/Gromacs_Utilities) инструментов для анализа траекторий и свойств динамики. Суть любого анализа сводится к пониманию специфики динамики конкретной системы. 

Результаты анализа выдаваемые GROMACS имеют расширение xvg ( программа GRACE), но формат самих файлов текстовой, так что построение графиков можно делать в excel. 

Предлагаю называть результаты анализа согласно общему шаблону: 
   - Tool-system-param, где 
      - Tool- это название программы которой проводили анализ
      - sytem- это либо b (бислой) либо dna (ДНК).
      - param- это некое дполнительное описание.

   - Пример :  rmsd-dna-1

Внимание ! Опции программы анализа вы можете узнать, набрав: gmx имяпрограммы –h

Связи с тем, мы работаем с разными системами, то для каждой системы предлагается свой подход к анализу:

   - [[Анализ результатов моделирование самосборки липидного бислоя | BilAnalysiss]]
   - [[Анализ результатов моделирование перехода А-формы ДНК в В-форму в воде | A2bAnalysis]]
   - [[Анализ результатов плавления ДНК в формамиде |DnaMelAnalysis]]
   - [[Анализ результатов плавления пептида в формамиде | PepMelAnalysis]]


Любой анализ начинают с визуального анализа движений молекул.

###  Пдсказака про Nglview и файлы Gromacs ###

Сначала импорт модулей

    import nglview
    import mdtraj

Создадим объект для траектории

    md =  mdtraj.load('b_pr.xtc', top='b_s.pdb')

Создадим объект nglview

    n = nglview.show_mdtraj(md) 
    n.clear_representations()
    n.add_representation(repr_type='licorice') 

И посмотрим анимацию

    n
 



