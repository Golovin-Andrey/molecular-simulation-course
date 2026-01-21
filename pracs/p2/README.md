

Установка
=========

- Создайте окружение

    сonda create --name psi4 --file list.psi4

- Запустите терминал в юпитере

    conda activate psi4
    python -m ipykernel install --user --name psi4 --display-name "Python (Psi4)"

Вычисление атомных орбиталей водорода
=====================================

Цель занятия: опираясь на уравнение построить электронную плотность в
одно-электронном атоме и сравнить с известными программами

Работа разделена на две части: расчёт плотности в Ipython Notebook с
сохранением в формате CUBE и визуализация в Pymol.

- В нашем notebook cначала загрузим модули scipy и numpy для эффективной работы с массивами и содержащими нужные функции

    import numpy
    import scipy.special
    import scipy.misc

- Также вам понадобиться функция от Андрея Демкива `[`http://kodomo.fbb.msu.ru/~golovin/ipynb/npy2cube.py`](http://kodomo.fbb.msu.ru/~golovin/ipynb/npy2cube.py)` , скачайте его в рабочую директорию, адаптируйте и подключите.

    import npy2cube

- Давайте зададим волновую функцию

    def w(n,l,m,d):
    
        x,y,z = numpy.mgrid[-d:d:30j,-d:d:30j,-d:d:30j]
    
        r = lambda x,y,z: numpy.sqrt(x**2+y**2+z**2)
        theta = lambda x,y,z: numpy.arccos(z/r(x,y,z))
        phi = lambda x,y,z: numpy.arctan(y/x)
        
        a0 = 1.
        
        R = lambda r,n,l: (2*r/n/a0)**l * numpy.exp(-r/n/a0) * scipy.special.genlaguerre(n-l-1,2*l+1)(2*r/n/a0)
        WF = lambda r,theta,phi,n,l,m: R(r,n,l) * scipy.special.sph_harm(m,l,phi,theta)
        absWF = lambda r,theta,phi,n,l,m: numpy.absolute(WF(r,theta,phi,n,l,m))**2
        
        ### может тут чего то не хватает?  
        return WF(r(x,y,z),theta(x,y,z),phi(x,y,z),n,l,m)

- Вставьте в код комментарии про каждую внутреннюю функцию (lambda)
- Давайте рассчитаем значения для первых трех уровней. Функция w выдает трехмерный массив из 30/30/30 элементов с неким шагом (или grid). 

    # определите шаг grid при заданном диапозоне от -d до d
    d=.....
    step= .....

    # Зададим цикл по перебору квантовых чисел

    for n in range(0,4):
        for l in range(0,n):
            for m in range(0,l+1,1):
                grid= .... 
                name='%s-%s-%s' % (n,l,m)
                # для сохранения нужно задать координаты старта grid и шаг по каждому направлению
                npy2cube.npy2cube(grid,(-d,....),(step,.....),name+'.cube')


- В результате работы скрипта появятся cube файлы, оценим их в 3Dmol

    import py3Dmol
    view = py3Dmol.view()
    alpha = open('1-0-0.cube','r').read()
    view.addVolumetricData(alpha, "cube", {'isoval': 0.04, 'color': "red", 'opacity': 0.5})
    view.zoomTo()
    view.show()

- Попробуйте их открыть в PyMol и построить volume для них.

- Попробуйте изменить окраску с помощью panel в colors

- Давайте создадим скрипт для PyMol для визуализации всех файлов

    ### Откуда эти цифры? 
    pml='''
    ### cut below here and paste into script ###
    cmd.volume_ramp_new('ramp007', [\
          0.005, 0.00, 0.00, 1.00, 0.00, \
          0.01,  0.00, 1.00, 1.00, 0.20, \
          0.015, 0.00, 0.00, 1.00, 0.00, \
        ])
    ### cut above here and paste into script ###
    '''

    for n in range(0,4):
        for l in range(0,n):
            for m in range(0,l+1,1):
                name='%s-%s-%s' % (n,l,m)
                # Загрузить cube файл
                # Отобразить электронную плотность (hint: volume)
                # Покрасить ее разумным образом 

    # запишите переменную в файл
    v=open(.....

- Модифицируйте скрипт как Вам нравится для наилучшего отображения
- Можно посмотреть орбитали ввиде isosurface в nglviwer. Посмотрите презентиацию Евы Смородины `[`https://docs.google.com/presentation/d/1S3E_YleBMWxl-ottIMsQAjPhMrQtmzSzFQvOOsPymY0/edit?usp=sharing`](https://docs.google.com/presentation/d/1S3E_YleBMWxl-ottIMsQAjPhMrQtmzSzFQvOOsPymY0/edit?usp=sharing)

- Загрузите изображения в Jupyter Notebook

    from IPython.display import display,Image
    display(Image=(file))

- Рассчитаем орбитали в программе Psi4 :

    import psi4
    import numpy as np
    psi4.core.set_output_file('output.dat')

- Зададим геометрию

    g = '''
             0 1
             C     0.000000     0.000000     0.000000
    '''
- Расчитаем энергию b орбитали

    m = psi4.geometry(g)
    psi4.set_options({"maxiter": 200, "fail_on_maxiter" :  True})
    ener=psi4.energy('scf/cc-pvtz', molecule = m )

    Расчёт орбиталей в Psi4:  информация  об api https://psicode.org/psi4manual/1.4.0/api/psi4.core.cubeproperties

- Сравните визуально Ваши орбитали и рассчитанные программой Psi4
