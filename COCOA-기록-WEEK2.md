# DAY1
랜덤뽑기 미션을 구현해봤는데 예외처리를 못했었고 IntelliJ에서 밑줄친 부분들이 있으면 넘어가지 말고 살펴보라는 피드백을 받았다.

* Local variable is redundant

작성한 코드에 밑줄이 많았고 눌러보면 다 적혀있었다. 로컬변수를 사용하지 않고도 더 간단하게 코드를 짤 수 있었다.

* 예외처리(Exception handling)

프로그램 실행 시 발생할 수 있는 예외의 발생에 대비해 코드를 작성하는 것

Exception 클래스가 모든 예외의 최고조상이다. 예외 클래스를 두 그룹으로 나눈다면 Exception 클래스와 RuntimeException 클래스로 나눈다.

Try - Catch문
```
try { //예외가 발생할 가능성 있는 문장 넣음
} catch (Exception1 e) { //Exception1이 발생할 경우, 처리하기 위한 문장 적음
} catch (ArithmeticException a) {
}
```

* throws 사용해서 메서드에 예외 선언

메소드를 사용하기 위해 어떤 예외들이 처리되어야 하는지 알 수 있다.

```
void method() throws Exception1, Exception2, ... {
      //메서드 내용
}
```
# DAY2
수업들은 내용 생각해보면서 호눅스 랜덤뽑기 따라코딩
 
final 제어자 : 상수(constant)는 값을 저장할 수 있는 공간이지만 변수와 달리 한번 값을 저장하면 다른 값으로 변경불가


# DAY3
* StringTokenizer : 문자열을 지정한 구분자로 쪼개주는 클래스 StringTokenizer(문자열변수, 구분자, true/false)

3번째 인수에 true가 오면 구분자도 토큰으로 취급, false는 생략가능

* InputStream은 바이트 단위로 데이터를 처리
* InputStreamReader는 char 단위로 데이터를 처리하도록 중개역할
* BufferedReader는 Stream에 Buffer를 두고 버퍼에 입력받은 문자를 어느정도 쌓아둔 뒤 한번에 문자열처럼 보냄

> 조건문 반복문 연습 