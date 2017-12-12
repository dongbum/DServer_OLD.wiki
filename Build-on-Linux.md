리눅스에서 빌드 방법

yum 으로 gcc와 gcc-c++ 패키지 설치

boost install
http://blog.83rpm.com/archives/1203 참고

/etc/profile 의 맨 마지막줄에 다음 행 추가
export BOOST_INCLUDE=/root/Library/boost_1_65_1 // 경로는 수정해주어야 함.
export BOOST_LIB=/root/Library/boost_1_65_1/stage/lib // 경로는 수정해주어야 함.

MySQL 커넥터 설치
https://dev.mysql.com/downloads/connector/cpp/ 에서 다운로드
source code 버전의 tar.gz 파일을 다운로드
/etc/profile 의 맨 마지막줄에 다음 행 추가
export MYSQL_INCLUDE=/root/Library/mysql-connector-c++-1.1.9 // 경로는 수정해주어야 함.
export MYSQL_DRIVER_INCLUDE=/root/Library/mysql-connector-c++-1.1.9/driver // 경로는 수정해주어야 함.

config.h 파일이 없다고 나오면
http://blog.83rpm.com/archives/4786 을 참조한다.

source /etc/profile 실행


make 실행
/usr/include/c++/4.8.2/bits/c++0x_warning.h:32:2: error: #error This file requires compiler and library support for the ISO C++ 2011 standard. This support is currently experimental, and must be enabled with the -std=c++11 or -std=gnu++11 compiler options.
 #error This file requires compiler and library support for the \
  ^

에러 발생시 컴파일 옵션에 -std=c++11 추가
