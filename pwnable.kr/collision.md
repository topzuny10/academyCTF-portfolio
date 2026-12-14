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
`hashcode` 변수를 선언하고 `0x21DD09EC`를 저장한다.
`check_password`함수를 만들고 문자열 변수 `p`를 선언한다.
변수 `ip`를 선언하고 `p`를 `int`를 가리키는 포인터로 변환한 뒤 저장한다.
변수 `i`와 `res`를 선언하고 `res`를 초기화한다.
`ip`가 가리키는 위치부터 `int` 값 5개를 읽어서 `res`에 더한다.

메인 함수에 `argc`와 `argc[]`를 선언한다.
만약 `argc`가 2 미만이면 프린트문을 출력한다.
`argv[1]`이 20바이트인지 검사하고 프린트문을 출력한다.
만약 `hashcode`가 `check_password` 함수와 같다면 `flag`가 주어진다.

