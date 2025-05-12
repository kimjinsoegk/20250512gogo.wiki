#include <stdio.h>
void PrintStringToAscii(char* s)
{
    for (int i = 0; s[i] != '\0'; ++i)
        printf(" % c : % d\n", s[i], s[i]);
    printf("\n")
}
int main()
{
    printf("%s\n", "Hello");

    PrintStringToAscii("Hello!");
    PrintStringToAscii("abc");
    PrintStringToAscii("12345678"); //아스피코드값 A 65 a97 암기
} // 시험문제야 다..


//#include <stdio.h>
//void PrintStringToAscii(char* s)
//{
//    for (int i = 0; s[i] != '\0'; ++i)
//        printf(" % c : % d\n", s[i], s[i]);
//}
//int main()
//{
//    printf("%s\n", "Hello");
//
//    PrintStringToAscii("Hello");
//} // 시험문제야 다..

//#include <stdio.h>
//int main()
//{
//    printf("%s\n", "Hello");
//
//    char* s = "Hello!";
//    for (int i = 0; s[i] != '\0'; ++i)
//        printf("%c : %d\n", s[i],s[i]);
//}

//#include <stdio.h>
//int main()
//{
//    printf("%s\n", "Hello");
//
//    char* s = "Hello!";
//    for (int i = 0; s[i] != '\0'; ++i)
//        printf("%c\n", s[i]);
//}

//#include <stdio.h>
//int main()
//{
//    printf("%s\n", "Hello");
//    char* s = "Hello";
//    for (int i = 0; i <5; ++i)
//    printf("%c\n", s[i]);
//}

//#include <stdio.h>
//int main()
//{
//    printf("%s\n", "Hello");
//    char* s = "Hello";
//    printf("%c\n", s[0]);
//    printf("%c\n", s[1]);
//    printf("%c\n", s[2]);
//    printf("%c\n", s[3]);
//    printf("%c\n", s[4]);
//    printf("%c\n", s[5]);
//}

//#include <stdio.h>
//int main()
//{
//    char* s = NULL;
//
//    s = "ABC";
//
//    char* s2 = s;
//    printf("%s %s\n", s, s2); //ABC,BC 출력
//}


//#include <stdio.h>
//int main()
//{
//    char* s = NULL;
//    s = "ABC";
//    char* s2 = s;
//    printf("%p %s\n", s, s); //문자열의 시작주소, 문자열 출력. %s는 주소가 와야함.
//    printf("%p %s\n", s + 1, s + 1); //1 증가한 주소 즉 , B문자열의 주소와 C가 출력
//}


//#include <stdio.h>
//int main()
//{
//   	char* s = NULL;
//    s = "ABC";
//
//    printf("%p %s\n", s, s); //문자열의 시작주소, 문자열 출력. %s는 주소가 와야함.
//    printf("%p %s\n", s+1, s+1); //1 증가한 주소 즉 , B문자열의 주소와 C가 출력
//}


//#include <stdio.h>
//int main()
//{
//	char* s = "ABC";
//	
//	printf("%s %s\n", s, "ABC"); // s는 문자열의 시작주소, "ABC" 는 문자열의 시작주소
//	printf("%s %s\n", s + 1, "ABC" + 1);
//	printf("%c %c\n", s[0], "ABC"[0]);
//	printf("%c %c\n", s[1], "ABC"[1]); 
//	// 이 코드 기말에 나옴
//}

//#include <stdio.h>
//int main()
//{
//	char* s = "ABC";
//	char arr[4] = "ABC"; //메모리공간 2개
//
//	printf("% s % s", s, &arr[0]);
//	printf("% s % s", s + 1, &arr[0] + 1); //널문자가 꼭 있어야함...
//
//
//	//c나 c++은 데이터를 저장할 때 1바이트 형식 char 배열로 저장. 포인터는 문자 못 담음. 문자가 시작하는 주소를 담아야함.
//
//}

//#include <stdio.h>
//int main()
//{
//	char* s = "ABC";
//	char arr[4] = "ABC"; //메모리공간 2개
//
//	printf("% s % s", s, arr);
//	
//	
//	//c나 c++은 데이터를 저장할 때 1바이트 형식 char 배열로 저장. 포인터는 문자 못 담음. 문자가 시작하는 주소를 담아야함.
//
//}


//#include <stdio.h>
//int main()
//{
//	printf("%c %s\n", 'A', "A"); // 앞에는 문자,뒤에는 문자열. 문자열 맨 뒤에는 널문자가 붙음. ex) "A"는 2바이트 메모리,"ABC"는 4바이트 메모리에 저장됨.
//
//}

//#include <stdio.h>
//int main()
//{
//	for (int i = 0; i < 26;++i)
//		printf("%d : %c\n", 'A' + i, 'A' + i); //문자는 정수라는 것을 계속 보여줌 , 작은 따옴표는 문자, 큰 따옴표는 문자열
//
//}


//#include <stdio.h>
//int main()
//{
//	for (int i = 0; i <26;++i)
//		printf("%d : %c\n", i, i);
//
//}

//#include <stdio.h>
//int main()
//{
//	for (int i = 'A'; i <= 'z';++i)
//		printf("%d : %c\n", i, i);
//
//}

//#include <stdio.h>
//int main()
//{
//	int n1 = 65;
//	int n2 = 'A';
//
//	printf("%d %d", n1, n2);
//	printf("%c %c", n1, n2);
//
//}

//#include <stdio.h>
//int main()
//{
//	int n = 65;
//	printf("%d %c\n", n, n);
//	printf("%d %c\n", n+1, n+1); //아스키문자 인코딩 방식?, 유니 코드가 세계 통용언어 - 이것만 배워도 좋음 utf-16코드로 다 표현?
//}


//#include <stdio.h>
//int main()
//{
//	int n = 65;
//	printf("%d %c\n", 65,65);
//	printf("%d %c\n", n,n);
//}

//#include <stdio.h>
//int main()
//{
//	int n = 65;
//	printf("%d", 65);
//	printf("%d", n);
//}


//#include <stdio.h>
//int main()
//{
//	char arr[2] = { 1,2 }; //1,2는 각각 arr[0],arr[1] 라고 불림. 메모리 공간은 2개
//	double darr[3] = { 1.1,2.2,3.3 }; //1.1,2.2,3.3 각각 darr[0], darr[1], darr[2], 메모리 공간 3개
//	char* pc = &arr[0]; // 주소를 담는 주소 포인터
//	double& pd = &darr[0]; // 주소를 담는 포인터
//}


//#include <stdio.h>
//int main()
//{
//	int n = 10;
//	int* p = &n;  //메모리 2개
//
//	*p = 20;
//}


//#include <stdio.h>
//int main()
//{
//	char c = 10;
//	double d = 4.5;
//	char* p1 = &c;
//	double* p2 = &d;
//}