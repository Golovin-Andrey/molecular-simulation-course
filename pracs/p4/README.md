
# Вычисление параметров для молекулярной механики #



> Суть задания состоит в определении констант ковалентных взаимодействий для молекулярной механики на основе квантово-химических расчётов. Пример подобной работы представлен в [http://ambermd.org/antechamber/gaff.pdf] статье о разработке поля gaff)

> Если задание будет сделано с помощью ASE то двойной бал. https://wiki.fysik.dtu.dk/ase/dev/index.html


##  Настройка среды  ##
- Терминал :

        source /home/anur/miniconda3/etc/profile.d/conda.sh
        conda activate psi4 
        python -m ipykernel install --user --name psi4 --display-name "Psi4 / Python" 

- Проверка в ноутбуке :

        import psi4
        import numpy as np
        psi4.core.set_output_file('output.dat')

- Мануал к Psi4 и расчёт орбиталей в Psi4: информация  об api https://psicode.org/psi4manual/1.4.0/api/psi4.core.cubeproperties

## Основное задание ##


- Вам предоставлена оптимизированная структура этана в виде z-matrix :

        inp = '''
        C 
        C 1  1.52986 
        H 1  1.08439  2 111.200 
        H 1  1.08439 2 111.200 3 120
        H 1  1.08439 2 111.200 3 -120
        H 2  1.08439 1 111.200 3 180
        H 2  1.08439 1 111.200 3 60
        H 2  1.08439 1 111.200 3 -60
        '''

Как вы видите, вместо значений длин и углов связей можно вставить значение. Наша цель состоит в том, что бы рассчитать 20 разных длинн связи с шагом 0.02 ангстрема для расчёта энергии в ORCA с разными значениями по длине *одной* из связей (C-C).


- Конечно можно сделать эти файлы вручную, но ожидается, что вы сделаете это средствами  *python* . 
- Предлагаю следующую функцию по запуску  Psi4:

        def run_psi4(inp):
            m = psi4.geometry(g)
            psi4.set_options({"maxiter": 200, "fail_on_maxiter" :  True})
            psi4.energy('scf/cc-pvtz', molecule = m )

            return ....


- Можно посмотреть:

        import py3Dmol
        view = py3Dmol.view()
        view.addModel(m.save_string_xyz_file(),'xyz')



- У вас есть зависимость энергии молекулы от длины одной связи. Эту зависимость можно построить в Excel. Вам предлагается сделать это в  matplotlib в Jupyter Notebook. 

Для matplotlib:

        %matplotlib inline
        import numpy as np
        import matplotlib.pyplot as plt
        from scipy import optimize 

        # fake x array , replace with real one
        x_o=np.arange(1,2,0.1)
        # fake y array, replace with energies
        y_o=-70+2*(x_o -1.58)**2 

        #function is  f(x)=k(b-x)^2 + a
        fitfunc = lambda p, x: p[0]*pow(p[1]-x,2) + p[2] # Target function
        errfunc = lambda p, x, y: fitfunc(p, x) - y # Error function

        p0 = [1,1, -79] # Initial guess for the parameters
        p1, success = optimize.leastsq(errfunc, p0[:], args=(x_o, y_o))
        print "Optimized params:", p1

        #Plot it
        plt.plot(x_o, y_o, "ro", x_o,fitfunc(p1,x_o),"r-",c='blue',alpha=0.5)
        plt.xlim(1,2)
        plt.show()




- Проделайте аналогичные операции для валентного угла HCС, его значения должны изменяться от 109.2 до 113.2. Сохраните полученные коэффициенты в отчёт. Примечание: не перезаписывайте файл со значениями энергий они Вам нужны для отчёта. Сравните полученные константы с данными из статьи о GAFF. Укажите возможные причины расхождений ваших результатов и публикацией.

 - Проделайте аналогичные операции для торсионного угла CC, его значения должны изменяться от -180 до 180 c шагом 12. Сохраните изображение и укажите в отчёте количество минимумов функции.

-  Увеличьте шаг до 0.1 ангстрема при расчёте связи. Постройте зависимость. Укажите какой функцией можно было бы аппроксимировать наблюдаемую зависимость. 

- Установите psiresp и рассчитайте точечные заряды для этана. 

        mamba install -c conda-forge psiresp

