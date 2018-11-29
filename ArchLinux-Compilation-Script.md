# ArchLinux Compilation Script
You should be able to compile the entire project just launching the following script in your terminal:

~~~
export ALGORITHMS_BUILD_TYPE=Release && \
export ALGORITHMS_PREFIX_SUDO=sudo && \
export ALGORITHMS_INSTALL_PREFIX=${HOME} && \
 \
 \
 \
${ALGORITHMS_PREFIX_SUDO} pacman -Syu --noconfirm && \
${ALGORITHMS_PREFIX_SUDO} pacman -S --noconfirm gcc cmake git make python python-pip && \
${ALGORITHMS_PREFIX_SUDO} pip install conan && \
(conan remote add conan-mpusz https://api.bintray.com/conan/mpusz/conan-mpusz || true) && \
cd ${ALGORITHMS_INSTALL_PREFIX} && \
git clone https://github.com/BiagioFesta/algorithms.git && \
cd algorithms && \
mkdir build && cd build && \
conan install --settings build_type=${ALGORITHMS_BUILD_TYPE} --settings compiler.libcxx=libstdc++11 --build=missing .. && \
cmake -DCMAKE_BUILD_TYPE=${ALGORITHMS_BUILD_TYPE} -DBUILD_BENCHMARK=YES .. && \
cmake --build . --config ${ALGORITHMS_BUILD_TYPE}
~~~

The first lines of the script set configuration variables. You should change in accordance with your environment settings.