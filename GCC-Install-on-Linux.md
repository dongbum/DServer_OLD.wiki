gcc설치전에 gmp, mpfr, mpc설치한다.

### gmp 설치
```
wget http://ftp.gnu.org/pub/gnu/gmp/gmp-5.1.2.tar.xz
tar xvf gmp-5.1.2.tar.xz
./configure
make
make install
```
### 설치
```
wget http://www.mpfr.org/mpfr-current/mpfr-3.1.2.tar.xz
tar xvf mpfr-3.1.2.tar.xz
./configure --with-gmp=/usr/local/
make
make install
```
### mpc 설치
```
wget http://www.multiprecision.org/mpc/download/mpc-1.0.tar.gz
tar xvfz mpc-1.0.tar.gz
./configure --with-gmp=/usr/local --with-mpfr=/usr/local
make
make install
```

gcc설치전 준비는 완료

### gcc설치
```
wget ftp://ftp.gnu.org/gnu/gcc/gcc-4.7.0/gcc-4.7.0.tar.gz
tar xvfz gcc-4.7.0.tar.gz
./configure --prefix=/usr/local/gcc-4.7 --enable-shared --enable-languages=c --enable-thread=posix --with-gmp=/usr/local --with-mpfr=/usr/local --with-mpc=/usr/local/
make
make install
```

```
configure: error: cannot compute suffix of object files: cannot compile
```
에러가 발생하면 gmp, mpfr, mpc설치된 라이브러리 경로가 추가되지 않아서 문제가 발생되므로 ld.so.conf에 /usr/local/lib라이브러기 경로를 추가해준다.

설치가 완료된 후

```
cp /usr/bin/g++ /usr/bin/g++_4.4.7 
rm /usr/bin/g++ 
ln -s /usr/local/gcc_4.7/bin/g++ /usr/bin/g++
```
를 통하여 링크시켜준다.

```
vim /etc/profile
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/gcc-4.7/lib64
```

```
/usr/include/gnu/stubs.h:7:27: fatal error: gnu/stubs-32.h: No such file or directory
```
발생시 아래와 같이 설치

glibc-devel 설치
yum -y install glibc-devel.i686
gcc -v를 통해서 버전확인