코딩 규칙을 정의한다.

* Windows와 Linux를 동시에 지원하는 것을 목표로 한다.
* Windows : Windows Server 2008 R2 부터 지원하는 것으로 한다.
* Linux : CentOS 6.6 이상을 지원하는 것을 목표로 한다.
* GCC는 최신 버전을 사용하는 것으로 한다.

1. SYSTEMTIME 구조에는 사용하지 않는다.
1. enum 사용시 타입은 사용하지 않는다.
```
enum UserProtocolNo
{
    USER_PROTOCOL_ECHO = 1,
};
```

* 사용하지 않는 헤더
1. <tchar.h> : OSX에서 지원 불가
1. <atlconv.h> : OSX에서 지원 불가