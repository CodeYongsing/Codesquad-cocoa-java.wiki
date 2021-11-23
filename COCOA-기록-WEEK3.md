# Day1

단의 추천으로 HackerRank란 사이트를 알게되었다. 영어로 되어있어서 영어공부까지 되는 중이다.

1. scanner.nextLine()

입력값을 넣을 때 nextInt(),next(), nextDouble() 뒤에 nextLine()을 쓰면 nextLine값이 출력이 안된다

입력 시 엔터값 전까지만 입력을 받고 엔터값은 남아있는데 nextLine()이 이걸 입력으로 처리해서 문제가 생김

nextLine()을 한 줄 더 추가해서 문제해결을 했다.

# Day2

1. printf
* %b : 불리언 형식으로 출력 (boolean)
* %d : 10진 정수 형식으로 출력 (decimal)
* %o : 8진 정수 형식으로 출력 (octal)
* %x, %X : 16진 정수 형식으로 출력 (hexa-decimal)
* %f : 부동소수점 형식으로 출력 (floating-point)
* %e, %E : 지수 표현식 형식으로 출력 (exponent)
* %c : 문자로 출력 (character)
* %s : 문자열로 출력 (string)
```
Scanner sc=new Scanner(System.in);
String s1=sc.next();
int x=sc.nextInt();
System.out.printf("%-15s%03d%n", s1 , x);
```
* %-15s : 문자열을 최소 15글자의 출력공간을 확보한다. - 때문에 좌측정렬이 된다 없으면 우측정렬됨
* %03d : 출력공간 3개가 생기고 빈공간이 0으로 채워진다.
* %n : 출력후에 줄바꿈을 해준다.
# Day3
> Scanner와 BufferedReader
1. Scanner
* 공란과 줄바꿈을 모두 입력값의 경계로 인식함
* 데이터타입이 입력받는 시점에 결정됨
* 문자열 파싱 가능

2. BufferedReader
* 일정한 크기의 데이터를 한번에 읽어 버퍼에 보관한 후, 사용자의 요청이 있을 때 버퍼에서 읽어오는 방식
* 라인단위로 입력 받음 (공백도 String으로 인식, 다른 데이터타입은 형변환 필요)
* 빠름

# Day4
> Static
* 여러 개의 인스턴스가 모두 공유가능한 값을 Static변수로 선언

인스턴스는 힙(heap) 메모리에 생성되고 각각의 메모리를 갖게됨. (인스턴스는 클래스에서 생성된 개개의 객체이다)

* Static 변수는 인스턴스가 생성될 때마다 다른 메모리를 가지는 것이 아니라 프로그램이 메모리에 load될 때 데이터 영역의 메모리에 생성됨

따라서 인스턴스의 생성과 관계없이 클래스 이름으로 직접 참조한다.
 