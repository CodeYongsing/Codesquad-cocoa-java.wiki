# 생성자
* 생성자는 객체를 생성할 때 new 연산자의 매개변수로 사용되는 메서드이다. 하나의 클래스에는 반드시 하나 이상의 생성자라 불리는 메서드가 있어야 한다.
* 생성자는 new 연산자에 의해 할당된 메모리 내의 멤버변수를 초기화한다.

> 생성자의 조건
1. 클래스명과 동일하게 지정해야 한다.
2. 반환형이 없다. 하지만 void형으로 명시하지 않는다.
3. 생성자는 객체를 생성할 때 한번만 호출한다.
4. 클래스에는 생성자가 반드시 있어야 한다. (생성자가 하나라도 선언되어 있지 않으면 JVM이 컴파일 중에 자동으로 만듬)
```
public class PracConstructor {
    public static void main(String[] args) {
        Practice prac = new Practice();
        Practice prac2 = new Practice(300,400);
        prac.show();
        prac2.show();

    }
    static class Practice {
        int x;
        int y;

        // 선언된 생성자는 new 연산자의 매개변수로 호출되고 Practice() 생성자가 실행되면서 메모리 초기화
        public Practice() {     
            x = 100;
            y = 200;
        }
        // 생성자 오버로딩
        public Practice(int aa, int bb) {     
            x = aa;
            y = bb;
        }

        void show(){
            System.out.println("x와y : "+x+","+y);
        }
    }
}
```
> 생성자의 오버로딩
* 하나의 클래스에서 같은 이름의 생성자를 오버로딩해서 사용가능하다. (생성자의 오버로딩)
* 여러 생성자를 사용할 때 생성자의 이름은 같지만, 생성자의 매개변수의 개수와 자료형은 반드시 달라야한다.

***
* 멤버변수는 초기화를 하지 않아도 자동으로 자료형에 맞는 기본값으로 초기화됨
* 지역변수는 사용하기 전에 반드시 초기화 해줘야함