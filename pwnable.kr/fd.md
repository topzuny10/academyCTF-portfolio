```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
char buf[32];
int main(int argc, char* argv[], char* envp[]){
        if(argc<2){
                printf("pass argv[1] a number\n");
                return 0;
        }
        int fd = atoi( argv[1] ) - 0x1234;
        int len = 0;
        len = read(fd, buf, 32);
        if(!strcmp("LETMEWIN\n", buf)){
                printf("good job :)\n");
                setregid(getegid(), getegid());
                system("/bin/cat flag");
                exit(0);
        }
        printf("learn about Linux file IO\n");
        return 0;

}
```

`c언어`에서 `read()`는 `바이트를 읽어 버퍼를 저장`하는 함수이다.
`atoi()`는 `문자열을 10진수로 변환`하는 함수이다.

`buf`사이즈는 32이고, 메인 함수에는 `argc, argv, envp`가 선언되었다.
만약 `argc`가 2보다 작을 경우, `printf`를 실행시킨다.

이후 `fd` 변수를 선언한다. 해당 변수는 `atoi()` 함수가 들어가며, `argv[1] - 0x1234`의 결과를 10진수로 변환한다.
`len`변수를 0으로 초기화한다.
`len` 문자열을 `read`함수로 바이트를 읽어 버퍼를 저장한다. 해당 함수를 표준입력(0) 형태로 만들어야하는데, 그러면 `fd=0`이어야 한다. 따라서 `argv[1] - 0x1234`가 0이면 된다.
이후에 만약 `LETMEWIN` 문자열을 입력할 경우 `flag` 파일이 주어지게 된다.

`0x1234`는 4660이므로 `argv[1]`는 4660이 된다.