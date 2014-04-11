= Compiling Fracture =


    svn checkout http://xxx/svnroot/fracture/trunk fracture
    cd fracture
    chmod +x ./autoconf/AutoRegen.sh
    chmod +x ./autoconf/mkinstalldirs
    ./autoconf/AutoRegen.sh
    chmod +x ./configure
    ./configure --enable-debug-symbols --with-llvmsrc=/opt/llvm-trunk --with-llvmobj=/opt/llvm-trunk
    make


If the configure line fails because you can't create executables, try:

  export LD_LIBRARY_PATH=/usr/local/lib:/usr/local/lib64


These library locations need precedence so the latest C++ stdlib is used.

= Compiling the C Backend =


    svn checkout xxxx cbe
    cd cbe
    chmod +x ./autoconf/AutoRegen.sh
    chmod +x ./autoconf/mkinstalldirs
    ./autoconf/AutoRegen.sh
    chmod +x ./configure
    ./configure --enable-debug-symbols --with-llvmsrc=/opt/llvm-trunk --with-llvmobj=/opt/llvm-trunk
    make


= On Ubuntu =


    ./configure --enable-debug-symbols --with-llvmsrc=/opt/llvm-trunk --with-llvmobj=/opt/llvm-trunk --disable-optimized



= On islhead1 =

    ./configure --enable-debug-symbols --with-llvmsrc=/opt/llvm-trunk --with-llvmobj=/opt/llvm-trunk LDFLAGS="-L/home/fjk1625/opt/lib" LIBS="-lreadline -lncurses" CXXFLAGS="-I/home/fjk1625/opt/include" CFLAGS="-I/home/fjk1625/opt/include" --prefix=/home/fjk1625/opt --disable-optimized

    make -j32 LIBS="-lreadline -lncurses -lpthread -ldl" CXXFLAGS="-I/home/fjk1625/opt/include" CFLAGS="-I/home/fjk1625/opt/include"


