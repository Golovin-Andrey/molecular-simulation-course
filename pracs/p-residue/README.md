Описание модфицированной аминокислоты в Gromacs
=================================

Сегодня мы попробуем описать N(6)-(pyridoxal phosphate)-L-lysine, это мордфикация лизина, которая встречается в примерно 600 структурах в PDB. Основная задача расчитать заряды так, что бы они были совместиы с силовым полем Amber99sb

- Основные пакеты и настройки
``` python
import os
import numpy as np
from IPython.display import HTML, display
from rdkit import Chem
from rdkit.Chem.Draw import IPythonConsole

import psiresp
psiresp.configs.RESP2=True
psiresp.grid.GridOptions.vdw_radii = { 'Br' : 3.95 }

from acpype import topol
from parmed import gromacs, amber, unit as u
import parmed

IPythonConsole.ipython_useSVG =True
IPythonConsole.molSize = (600, 400) 
```
- Начнем с того, что надо задать молекулу аминокислоты с "заглушками", которые имитируют окружение в составе пептидной цепи.
Я предлагаю для этого добавить метильную группу к аминогруппе и метиламин к карбокси группе. 
```
LLP = 'Cc1c(c(c(cn1)COP(=O)([O-])[O-])/C=N/CCCCC(C(=O)O)N)O'  -->
LLP = 'Cc1c(c(c(cn1)COP(=O)([O-])[O-])/C=N/CCCCC(C(=O)ONC)NC)O'
```
- Для этой молекулы надо расчитать конформеры, провести оптимизацию геометрии и поверхность электростатического потенциала с помощью psiresp

- Построим молекулу в rdkit и визуализируем номера атомов

```
LLP_mol = psiresp.Molecule.from_smiles(
    LLP,  optimize_geometry=True,
    conformer_generation_options=dict(n_max_conformers=3, keep_original_conformer=False),
)

for atom in LLP_mol.rdmol.GetAtoms():
        atom.SetAtomMapNum(atom.GetIdx())

LLP_mol.rdmol
```

- Выполните расчёты согласно мануалу к psiresp, https://psiresp.readthedocs.io/en/latest/
```
job = psiresp.Job(molecules=mols, working_directory="no_server_working_directory",n_processes=2)
job.run()
....
```

- Зададим список атомов для которых  сумарный заряд должен быть -2, это наш остаток **без** заглушек
```
LLP_mol = job.molecules[-1]
constraints = psiresp.ChargeConstraintOptions()
dummies = [25,47,48,...] 
dummies = [ i-1 for i in dummies ] # Number to index
atoms = []
for i,a in enumerate(LLP_mol.atoms):
    if not i in dumies:
        atoms.append(a)
constraints.add_charge_sum_constraint(-2,atoms )
job.charge_constraints = constraints
charges_pll = job.run()
```

- C помощью acpype создадим топологию для нашей молекулы 
```
LLP_mol[atoms].to_mdanalysis().atoms.write('llp.pdb')

mol = topol.ACTopol('llp.pdb',chargeType='user',basename='llp',outTopol='gmx')
mol.createACTopol()
mol.createMolTopol()
## Read topology with parmed
top = gromacs.GromacsTopologyFile(f'llp.acpype/llp_GMX.itp')
```
- На выходе мы имеем топологию для остатка, но этого не применимо  для построения пептида с таким остатком. Найдите файл **aminoacds.rtp** в директории Gromacs для силового поля amber99sb .
- Изучите содержание для аминкислот в запясях rtp и ваши результаты в тополгии itp. 
- Напишите функцию конвертации из itp в rtp.
- В директиве **[ bonds ]** укажите какой атом присодияется к С концу (наверное азот?) а какой к N концу. Используйте аналогию с другими аминоксислотами. Сохраните результат в файл llp.rtp и поместите его в директорию  силового поля.
- Постройте pdb файл в PyMol c трипептидом ALA-LLP-ALA. 
- Постройте топологию пептида в Gromacs и проведите оптимизацию геометрии.

