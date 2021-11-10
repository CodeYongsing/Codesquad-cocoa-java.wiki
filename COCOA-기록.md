# WEEK1
## DAY1

>개발환경 세팅
* IntelliJ / jdk11 / git CLI / GUI

현업에서 많이 쓰는 환경에 맞게 세팅했다.
설치부터 삐걱대서 사용법을 익히는 데 시간이 좀 걸릴 것 같다.

GUI(그래픽 유저 인터페이스) - 마우스로 클릭해서 사용가능 (sourcetree라는 GUI를 설치했다)

CLI(커맨드 라인 인터페이스) - 명령어를 하나씩 입력하는 방식

Git Bash : CLI 방식으로 Git을 사용할 수 있는 환경

>Git/GitHub
Git : 버전 관리 시스템
GitHub : Git으로 관리하는 프로젝트를 올려둘 수 있는 곳

* 마크다운 문법

* clone / add / commit / push

commit : 버전 관리를 통해 생성된 파일이나 그 행위

push : 로컬저장소의 커밋을 원격저장소에 올리는 것 (pull 은 반대)

로컬저장소 : Git으로 버전 관리하는 내 컴퓨터 안의 폴더

원격저장소(Repository) : GitHub에서 협업하는 공간

* IntelliJ와 연동

## DAY2
Git CLI/GUI 사용법 익히기

## DAY3
생활코딩 강의 - 기초용어 개념 정리

* Method
* Variable
* Class
* Package
* 조건문
* 반복문


## DAY4
Repository를 보기 깔끔하게 하려고 지우고 다시 push했다. 프로젝트를 하나 더 push 하려고 하니까 에러남..

Git/GitHub 연동이 자유자재로 안되서 진유림님의 인프런강의

* gitignore

.gitignore를 사용해서 원하지 않는 log file, backup file, 컴파일된 파일 등을 제외시켜 원격저장소를 관리할 수 있다.


* 커밋 내역 삭제

>$ git reset Head~숫자
---

미션이 버거워서 기초강의를 들었는데 비중을 줄이고 팀원들 코드보고 찾아보면서 랜덤뽑기미션 하나라도 구현해보기로 했다.


* Collections Framework

**컬렉션프레임워크는 다수의 데이터를 효과적으로 처리할 수 있게 표준화된 방법을 제공하는 '클래스의 집합'**

**1. List 2. Set 3. Map 세가지 주요 인터페이스가 있다.**

## DAY5
백준 알고리즘 1000
* BufferedReader / Scanner ?
* StringTokenizer ?
* throws IOException ?

# WEEK2
## DAY1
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
## DAY2
수업들은 내용 생각해보면서 호눅스 랜덤뽑기 따라코딩
 
final 제어자 : 상수(constant)는 값을 저장할 수 있는 공간이지만 변수와 달리 한번 값을 저장하면 다른 값으로 변경불가


## DAY3
* StringTokenizer : 문자열을 지정한 구분자로 쪼개주는 클래스 StringTokenizer(문자열변수, 구분자, true/false)

3번째 인수에 true가 오면 구분자도 토큰으로 취급, false는 생략가능

* InputStream은 바이트 단위로 데이터를 처리
* InputStreamReader는 char 단위로 데이터를 처리하도록 중개역할
* BufferedReader는 Stream에 Buffer를 두고 버퍼에 입력받은 문자를 어느정도 쌓아둔 뒤 한번에 문자열처럼 보냄

> 조건문 반복문 연습 