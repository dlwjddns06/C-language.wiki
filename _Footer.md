```c
#include <stdio.h>
void PrintHello(int size)
{
	for(int i=0; i<size; ++i)
		printf("Hello: %d\n", i+1);
	puts(""); //줄바꿈
}
int main()
{
	PrintHello(2); //Hello 2번 출력
	PrintHello(3); //Hello 3번 출력
	PrintHello(10); //Hello 10번 출력
}