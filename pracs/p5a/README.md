
# Установка вариантов Gromacs #



Традиционные ссылки на полезные ресурсы: 
- Инструкция по установка  GROMACS находятся [https://manual.gromacs.org/current/install-guide/index.html](здесь).



*Сегодня мы будем изучать как собрать Gromacs с CUDA для метадинамики и QM/MM вариант*


## Установка Gromacs c CUDA ##

- Версия Ubuntu должна быть не менее 22.04
- Установим NVIDIA driver
       
      nvidia-detector
      sudo apt  install $(nvidia-detector)

- Установим CUDA
 
      wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.0-1_all.deb
      sudo dpkg -i cuda-keyring_1.0-1_all.deb
      sudo apt update
      sudo apt install cuda-toolkit

- Поставим cmake

      conda activate base
      pip install cmake

- Скачаем Gromacs 

      cd /tmp      
      wget https://ftp.gromacs.org/gromacs/gromacs-2025.4.tar.gz
      tar xvfz gromacs-2025.4.tar.gz
      cd gromacs-2025.4

- Соберем Gromacs

      mkdir build ; cd build
      cmake ..  -DGMX_BUILD_OWN_FFTW=ON  -DGMX_GPU=cuda -DCMAKE_PREFIX_PATH=$(update-alternatives --list cuda)   -DCMAKE_INSTALL_PREFIX=/home/sirius/progs
      make -j8
      make install 

- Проверка 
 
      source /home/sirius/progs/bin/GMXRC.bash
      gmx
      ldd /home/sirius/progs/bin/gmx
       

## Установка Plumed ##

- Скачиваем Plumed

      sudo apt install git cmake gawk libblas-dev liblapack-dev libmatheval-dev openmpi-bin libopenmpi-dev 
      cd  tmp
      wget https://github.com/plumed/plumed2/releases/download/v2.9.4/plumed-src-2.9.4.tgz

- Собираем Plumed
      
      cd /tmp/
      tar xvfz plumed-src-2.9.4.tgz
      cd plumed2
      ./configure --prefix=/home/sirius/progs --enable-modules=all
      make -j8
      make install

- Добавляем переменные

      export LD_LIBRARY_PATH=/home/sirius/progs/lib:${LD_LIBRARY_PATH}
      export PLUMED_KERNEL=/home/sirius/progs/lib/libplumedKernel.so
