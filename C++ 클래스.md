```cpp
#include <iostream>
#include <string>

class Person {
private:
    std::string name;
    int age;

public:
    Person(const std::string& name, int age)
    : name(name), age(age) {}

    void introduce() const {
        std::cout << "이름: " << name
        << ", 나이: " << age << '\n';
    }
};

int main() {
    Person person("홍길동", 20);
    person.introduce();

    return 0;
}
```
해당 코드는 Person이라는 클래스로 사람의 이름과 나이를 출력하는 예제이다.
C++의 `class`는 데이터와 그 데이터를 처리하는 함수를 하나로 묶는 사용자 정의 자료형이다.

```asm
Dump of assembler code for function main():
   0x0000000000400526 <+0>:     push   rbp
   0x0000000000400527 <+1>:     mov    rbp,rsp
   0x000000000040052a <+4>:     push   rbx
   0x000000000040052b <+5>:     sub    rsp,0x68
   0x000000000040052f <+9>:     lea    rax,[rbp-0x19]
   0x0000000000400533 <+13>:    mov    QWORD PTR [rbp-0x18],rax
   0x0000000000400537 <+17>:    nop
   0x0000000000400538 <+18>:    nop
   0x0000000000400539 <+19>:    lea    rdx,[rbp-0x19]
   0x000000000040053d <+23>:    lea    rax,[rbp-0x40]
   0x0000000000400541 <+27>:    mov    esi,0x40322c
   0x0000000000400546 <+32>:    mov    rdi,rax
   0x0000000000400549 <+35>:    call   0x400830 <_ZNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEC2IS3_EEPKcRKS3_>
   0x000000000040054e <+40>:    lea    rcx,[rbp-0x40]
   0x0000000000400552 <+44>:    lea    rax,[rbp-0x70]
   0x0000000000400556 <+48>:    mov    edx,0x14
   0x000000000040055b <+53>:    mov    rsi,rcx
   0x000000000040055e <+56>:    mov    rdi,rax
   0x0000000000400561 <+59>:    call   0x400664 <_ZN6PersonC2ERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEi>
   0x0000000000400566 <+64>:    lea    rax,[rbp-0x40]
   0x000000000040056a <+68>:    mov    rdi,rax
   0x000000000040056d <+71>:    call   0x400736 <_ZNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEED2Ev>
   0x0000000000400572 <+76>:    lea    rax,[rbp-0x19]
   0x0000000000400576 <+80>:    mov    rdi,rax
   0x0000000000400579 <+83>:    call   0x400ac8 <_ZNSt15__new_allocatorIcED2Ev>
   0x000000000040057e <+88>:    nop
   0x000000000040057f <+89>:    lea    rax,[rbp-0x70]
   0x0000000000400583 <+93>:    mov    rdi,rax
   0x0000000000400586 <+96>:    call   0x400698 <_ZNK6Person9introduceEv>
   0x000000000040058b <+101>:   mov    ebx,0x0
   0x0000000000400590 <+106>:   lea    rax,[rbp-0x70]
   0x0000000000400594 <+110>:   mov    rdi,rax
   0x0000000000400597 <+113>:   call   0x4006f6 <_ZN6PersonD2Ev>
   0x000000000040059c <+118>:   mov    eax,ebx
   0x000000000040059e <+120>:   jmp    0x4005e6 <main()+192>
   0x00000000004005a0 <+122>:   mov    rbx,rax
   0x00000000004005a3 <+125>:   lea    rax,[rbp-0x40]
   0x00000000004005a7 <+129>:   mov    rdi,rax
   0x00000000004005aa <+132>:   call   0x400736 <_ZNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEED2Ev>
   0x00000000004005af <+137>:   jmp    0x4005b4 <main()+142>
   0x00000000004005b1 <+139>:   mov    rbx,rax
   0x00000000004005b4 <+142>:   lea    rax,[rbp-0x19]
   0x00000000004005b8 <+146>:   mov    rdi,rax
   0x00000000004005bb <+149>:   call   0x400ac8 <_ZNSt15__new_allocatorIcED2Ev>
   0x00000000004005c0 <+154>:   nop
   0x00000000004005c1 <+155>:   mov    rax,rbx
   0x00000000004005c4 <+158>:   mov    rdi,rax
   0x00000000004005c7 <+161>:   call   0x400430 <_Unwind_Resume@plt>
   0x00000000004005cc <+166>:   mov    rbx,rax
   0x00000000004005cf <+169>:   lea    rax,[rbp-0x70]
   0x00000000004005d3 <+173>:   mov    rdi,rax
   0x00000000004005d6 <+176>:   call   0x4006f6 <_ZN6PersonD2Ev>
   0x00000000004005db <+181>:   mov    rax,rbx
   0x00000000004005de <+184>:   mov    rdi,rax
   0x00000000004005e1 <+187>:   call   0x400430 <_Unwind_Resume@plt>
   0x00000000004005e6 <+192>:   mov    rbx,QWORD PTR [rbp-0x8]
   0x00000000004005ea <+196>:   leave
   0x00000000004005eb <+197>:   ret
End of assembler dump.
```
c++코드를 g++로 컴파일해서 어셈블리로 출력한 결과이다.
```asm
0x400556 <+48>    mov edx,0x14
0x40055b <+53>    mov rsi,rcx
0x40055e <+56>    mov rdi,rax
0x400561 <+59>    call 0x400664
```
해당 부분에서(main) Person이라는 생산자를 호출하고 
```asm
0x400586 <+96>: call 0x400698
```
이 부분에서 
```cpp
person.introduce();
```
이 부분이 호출된다.
클래스는 바이너리에서 두 부분으로 나뉜다.
- 객체 데이터: `name`, `age`가 메모리에 저장됨
- 멤버 함수: 생성자, `introduce()`, 소멸자가 코드 영역에 따로 저장됨
```
Person 생성자       0x400664
introduce()         0x400698
소멸자              0x4006f6
```
