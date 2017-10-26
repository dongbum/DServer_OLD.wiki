다음의 옵션을 이용해 부스트 라이브러리를 빌드한다.

```
b2 variant=debug,release link=static,shared threading=multi address-model=64 –without-mpi -j8 stage
```