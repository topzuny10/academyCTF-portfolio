Daddy told me about cool MD5 hash collision today. I wanna do something like that too!  
아빠가 오늘 멋진 MD5 해시 충돌에 대해 얘기해 주셨어요. 나도 그런 걸 해보고 싶어!
```c
#include <stdio.h>
#include <string.h>
unsigned long hashcode = 0x21DD09EC;
unsigned long check_password(const char* p){
        int* ip = (int*)p;
        int i;
        int res=0;
        for(i=0; i<5; i++){
                res += ip[i];
        }
        return res;
}

int main(int argc, char* argv[]){
        if(argc<2){
                printf("usage : %s [passcode]\n", argv[0]);
                return 0;
        }
        if(strlen(argv[1]) != 20){
                printf("passcode length should be 20 bytes\n");
                return 0;
        }

        if(hashcode == check_password( argv[1] )){
                setregid(getegid(), getegid());
                system("/bin/cat flag");
                return 0;
        }
        else
                printf("wrong passcode.\n");
        return 0;
}
```
취약점은 다음과 같다.
```c
int* ip = (int*)p;
res += ip[i];
```
문자열을 `int *`로 강제 변환한다. 입력 주소의 정렬을 보장하지 않는다. 시스템의 엔디언에 따라 값이 달라진다. `int` 합산 결과가 범위를 넘으면 문제가 생길 수 있다. 서로 다른 입력이 같은 합계를 만들 수 있다.