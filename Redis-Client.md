Redis를 사용하기 위한 클라이언트

## C++ 클라이언트
http://redis.io/clients 에서 배포중인 C++ 클라이언트 라이브러리들에 대한 조사

### C++ Client
* 최근 6개월간 커밋되지 않음. (2011년 3월이 마지막 커밋)
* Redis 2.0 버전대까지 지원하도록 개발되었다고 함. (현재 레디스 버전은 3.X)
### redis-client for C++
* 리눅스 빌드와 윈도우 빌드 모두를 지원하고 있음.
* 실제로 윈도우에서 VS2013으로 빌드해본 결과 에러로 인하여 빌드가 안됨.
* 라이브러리의 크기가 크다. (여러개의 프로젝트와 라이브러리들이 의존성을 가지고 연결되게 되어있음)
### redis3m
* boost 에 의존성을 가지고 있다.
### redisclient
* boost 에 의존성을 가지고 있다.
### redox
* Thread-safe하다. 멀티스레드 환경에서 하나의 클라이언트를 사용해도 문제 없음.
* hiredis 라이브러리에 의존성을 가지고 있다. (hiredis는 C로 구현된 Redis 클라이언트)
* hiredis는 원래 리눅스용으로 개발된게 아닐까 추측된다.
1. 리눅스 전용 헤더파일과 라이브러리(ex : <sys/time.h>, <sys/ev.h> 등)를 사용하게 되어있음.
1. libev 등의 라이브러리 의존성을 해결해나가는데 시간이 많이 걸릴 것으로 예상됨.
1. libev 라이브러리는 Unix/Linux 용으로만 개발되었고 Windows용으로는 존재하지 않는다고 함. (http://namocom.tistory.com/318)
### SimpleRedisClient
* 공식적으로는 2.6, 2.8만 지원 중.
* .cpp와 .h 파일 각각 하나씩으로만 구성됨. (제일 간단)
* 리눅스 기준으로 개발되었음.
* 많은 헤더파일과 리눅스 전용 함수들(backtrace 등)을 마이그레이션 해야함.

***

## C# 클라이언트

### Booksleeve
* 사용하기 편리한 C# 클라이언트로는 Booksleeve가 있다. (https://code.google.com/p/booksleeve)
* 하지만 개발이 중단 되었고 잠재적 메모리 누수 가능성이 있다고 한다.  (http://devsw.tistory.com/164)
* Visual Studio의 Nuget 패키지에서 Booksleeve로 검색하여 설치 가능하다.
### StackExchange.Redis
* Booksleeve 개발자가 개발을 시작했다.
* https://github.com/StackExchange/StackExchange.Redis 에서 진행 중이다.
* Redis C# 클라이언트 중 권장하는 클라이언트이다.
* Visual Studio의 Nuget 패키지에서 StackExchange.Redis로 검색하여 설치 가능하다.