# 5-4. Object,  Objects 클래스

# Object 클래스

### toString 메소드

객체의 값을 문자열(또는 [클래스명@16진수해시코드](mailto:%ED%81%B4%EB%9E%98%EC%8A%A4%EB%AA%85@16%EC%A7%84%EC%88%98%ED%95%B4%EC%8B%9C%EC%BD%94%EB%93%9C))로 만들어서 리턴

![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/9600dfed-1e2e-44d4-acf4-5344fb41d90c.png)

- 호출 방법
    
    ```java
    //toString 메소드의 사용 예 (1)
    import java.io.File;
    class ObjectExample1 {
        public static void main(String args[]) {
            File file = new File("C:\\뻐꾸기");
    		    Date date = new Date();
    		    Object obj = new Object();
    		    GoodsStock obj1 = new GoodsStock(“57293”, 100);
    
            System.out.println(file.toString());
    		    System.out.println(date.toString());
    		    System.out.println(obj.toString());
    		    System.out.println(obj1.toString());
        }
    }
    
    class GoodsStock {
        String goodsCode;
        int stockNum;
        GoodsStock(String goodsCode, int stockNum) {
            this.goodsCode = goodsCode;
            this.stockNum = stockNum;
        }
    }
    ```
    
    ```
    C:\뻐꾸기
    Thu Aug 11 22:58:41 KST 2016
    java.lang.Object@70dea4e
    goback2u.GoodsStock@5c647e05
    ```
    
- toString 메소드의 오버라이딩
    
    ```java
    class ObjectExample2 {
        public static void main(String args[]) {
            GoodsStock obj = new GoodsStock(“57293”, 100);
            String str = obj.toString();            //왼쪽 두줄 대신에
            System.out.println(str);            //System.out.println(obj); 해도 됨
        }
    }
    
    class GoodsStock {
        String goodsCode;
        int stockNum;
        GoodsStock(String goodsCode, int stockNum) {
            this.goodsCode = goodsCode;
            this.stockNum = stockNum;
        }
        public String toString() {
            String str = "상품코드:" + goodsCode + " 재고수량:" + stockNum;
            return str;
        }
    }                                // 상품코드:57293 재고수량:100
    ```
    
- 문자열 연결 연산자 ‘+’, System.out.println(obj)에 의해 자동 호출됨
    
    ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/60641556-f852-475b-8adf-ab11f0c01d3b.png)
    
    ```java
    //상품 재고 클래스
    class GoodsStock {
        String goodsCode;      // 상품코드
        int stockNum;          // 재고수량
        GoodsStock(String goodsCode, int stockNum) {
            this.goodsCode = goodsCode;
            this.stockNum = stockNum;
        }
        public String toString() {
            String str = "상품코드:" + goodsCode + " 재고수량:" + stockNum;
            return str;
        }
    }
    
    //문자열 연결 연산자에 의해 자동 호출되는 예
    class ObjectExample3 {
        public static void main(String args[]) {
            GoodsStock obj = new GoodsStock(“57293”, 100);
            String str = “재고 정보 = ” + obj;
            System.out.println(str);
        }
    }
    
    //System.out.println 메소드에 의해 자동 호출되는 예
    class ObjectExample4 {
        public static void main(String args[]) {
            GoodsStock obj = new GoodsStock(“73527”, 200);
            System.out.println(obj);
        }
    }
    ```
    

### equals 메소드

객체가 가지고 있는 값을 비교, 비교 연산자인 ==과 동일한 결과를 리턴

![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/5dcb015c-4fa8-4483-9fc4-524095c23b59.png)

- 호출 방법
    
    ```java
    import java.util.GregorianCalendar;
    class ObjectExample5 {
        public static void main(String args[]) {
            GregorianCalendar obj1 = new GregorianCalendar(2007, 0, 1);
            GregorianCalendar obj2 = new GregorianCalendar(2007, 0, 1);
            if (obj1.equals(obj2))
                System.out.println("같음");
            else
                System.out.println("다름");
        }
    }                                            같음
    ```
    
    ```java
    //원 클래스를 사용하는 프로그램
    class ObjectExample6 {
        public static void main(String args[]) {
            Circle obj1 = new Circle(5);
            Circle obj2 = new Circle(5);
            if (obj1.equals(obj2))
                System.out.println("같음");
            else
                System.out.println("다름");
        }
    }
    //이 경우 결과는 다름이라 나옴, 객체의 equals() 메소드는 생성된 객체의 주소를 비교하기 때문
    
    class Circle {
        int radius;
        Circle(int radius) {
            this.radius = radius;
        }
    }
    ```
    
- equals 메소드의 오버라이딩
    
    ```java
    class Circle {
        int radius;
        Circle(int radius) {
            this.radius = radius;
        }
    
        public boolean equals(Object obj) {
            if (!(obj instanceof Circle))
                return false;
            Circle circle = (Circle) obj;
            if (radius == circle.radius)
                return true;
            else
                return false;
        }
    }            //같음 이라는 결과를 보려면 equals() 메소드를 재정의할 것!
    ```
    

연습문제 소스

```java
class ObjectExample5 {
    public static void main(String args[]) {
        Sungjuk obj1 = new Sungjuk("A001", "이기자", 88, 88, 88);
        Sungjuk obj2 = new Sungjuk("A001", "이기자", 88, 88, 88);
        if (obj1.equals(obj2))
            System.out.println("같음");
        else
            System.out.println("다름");
    }
}

public class Sungjuk {
    String hakbun, irum;
    int kor, eng, math, tot;
    double avg;
    String grade;

    Sungjuk(String hakbun, String irum, int kor, int eng, int math)
    {
        this.hakbun = hakbun;
        this.irum = irum;
        this.kor = kor;
        this.eng = eng;
        this.math = math;
    }

    //재정의된 equals() 메소드
    public boolean equals(Object obj){
        if(!(obj instanceof Sungjuk)){
            return false;
        }
        Sungjuk sung = (Sungjuk) obj;
        if(hakbun.equals(sung.hakbun) && irum.equals(sung.irum)
                && kor==sung.kor && eng==sung.eng
                &&math==sung.math){
            return true;
        }else{
            return false;
        }
    }
}
```

### clone 메소드

객체를 복사하는 메소드, 클래스의 복제 가능 여부는 Clonable 인터페이스의 구현 여부로 결정됨

- 호출 방법
    
    ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/741029b1-64bc-43fc-96dc-056cf96289e4.png)
    
    ```java
    clone 메소드의 호출 예
    import java.util.GregorianCalendar;
    class ObjectExample7 {
        public static void main(String args[]) {
            GregorianCalendar obj1 = new GregorianCalendar(2007, 0, 1);
            GregorianCalendar obj2 = (GregorianCalendar) obj1.clone();
            System.out.printf("%tF%n", obj1);
            System.out.printf("%tF%n", obj2);
        }
    }
    ```
    
- 복제 가능한 클래스 만드는 방법
    - Cloneable 인터페이스를 구현하고 clone 메소드를 오버라이드하도록 만든다
        
        ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/35ee28b6-b0ca-419e-8082-55477ced3025.png)
        
    - clone 메소드 안에서 Object 클래스의 clone 메소드를 호출
        
        ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/30b0f059-3f76-49f3-884d-bb2ab5bdd3c0.png)
        
    - clone 메소드 호출 부분을 try 문으로 묶어서 CloneNotSupportedException을 처리
        
        ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/fadfb135-6a1c-4c43-946a-cad9324c33b5.png)
        
    
    ```java
    //clone 메소드의 오버라이딩 예
    //복제 가능한 직사각형 클래스
    class Rectangle implements Cloneable {
        int width, height;
        Rectangle(int width, int height) {
            this.width = width;
            this.height = height;
        }
        public Object clone() {
            try {
                return super.clone();
            }
            catch (CloneNotSupportedException e) {
                return null;
            }
        }
    }
    
    //직사각형 클래스를 사용하는 프로그램
    class ObjectExample8 {
        public static void main(String args[]) {
            Rectangle obj1 = new Rectangle(10, 20);
            Rectangle obj2 = (Rectangle) obj1.clone();
            System.out.println("obj1 = " + obj1.width + "x" + obj1.height);
            System.out.println("obj2 = " + obj2.width + "x" + obj2.height);
        }
    }
    ```
    
- 얕은 복제 : 단순히 필드값을 복사해서 객체를 복제(기본타입: 값 복사, 참조타입: 번지 복사)
    
    ```java
    public class Member implements Cloneable {
        public String id;
        public String name;
        public String password;
        public int age;
        public boolean adult;
        public GoodsStock goodsStock;
    
        public Member(String id,  String name, String password, int age,
                            boolean adult, GoodsStock goodsStock ) {
            this.id = id;
            this.name = name;
            this.password = password;
            this.age = age;
            this.adult = adult;
            this.goodsStock = goodsStock;
        }
    
        public Member getMember() {
            Member cloned = null;
            try {
                cloned = (Member) clone();
            } catch (CloneNotSupportedException e) {
                e.printStackTrace();
            }
            return cloned;
        }
    }
    
    public class GoodsStock {
        String goodsCode;
        int stockNum;
        GoodsStock(String goodsCode, int stockNum) {
            this.goodsCode = goodsCode;
            this.stockNum = stockNum;
        }
        public String toString() {
            String str = "상품코드:" + goodsCode + " 재고수량:" + stockNum;
            return str;
        }
    }
    
    public class MemberExample {
        public static void main(String[] args) {
            Member original = new Member("blue", "홍길동", "12345", 25, true,
    new GoodsStock("String", 10));
            Member cloned =  original.getMember();
            cloned.password = "67890";
            cloned.goodsStock.goodsCode = "Integer";
            original.goodsStock.stockNum = 50;
    
            System.out.println("[복제 객체의 필드값]");
            System.out.println("id: " + cloned.id);
            System.out.println("name: " + cloned.name);
            System.out.println("password: " + cloned.password);
            System.out.println("age: " + cloned.age);
            System.out.println("adult: " + cloned.adult);
            System.out.println("goodsCode : " + cloned.goodsStock);
    
            System.out.println();
    
            System.out.println("[원본 객체의 필드값]");
            System.out.println("id: " + original.id);
            System.out.println("name: " + original.name);
            System.out.println("password: " + original.password);
            System.out.println("age: " + original.age);
            System.out.println("adult: " + original.adult);
            System.out.println("goodsCode : " + original.goodsStock);
        }
    }
    ```
    
    ```
    [복제 객체의 필드값]
    id: blue
    name: 홍길동
    password: 67890
    age: 25
    adult: true
    goodsCode : 상품코드:Integer 재고수량:50
    
    [원본 객체의 필드값]
    id: blue
    name: 홍길동
    password: 12345
    age: 25
    adult: true
    goodsCode : 상품코드:Integer 재고수량:50
    ```
    
- 깊은 복제 : 참조하고 있는 객체도 같이 복제, Object의 clone() 메소드를 재정의해서 참조 객체를 복제하는 코드를 직접 작성해야 한다.
    
    ```java
    import java.util.Arrays;
    
    public class Member implements Cloneable {        //1. Cloneable 인터페이스를 구현
        public String name;
        public int age;
        public int[] scores;
        public Car car;
    
        public Member(String name, int age, int[] scores, Car car) {
            this.name = name;
            this.age = age;
            this.scores = scores;
            this.car = car;
        }
    
        @Override                    //2. clone 메소드를 오버라이드
        protected Object clone() throws CloneNotSupportedException {
            Member cloned = (Member) super.clone();            //name, age를 복제(얕은)
            cloned.scores = Arrays.copyOf(this.scores, this.scores.length);    //scores를 복제한다.
            cloned.car = new Car(this.car.model);            //car를 복제한다.
            return cloned;                    //깊은 복제된 Member 객체를 리턴
        }
                    //3. clone 메소드 안에서 Object 클래스의 clone 메소드를 호출
        public Member getMember() {
            Member cloned = null;
            try {
                cloned = (Member) clone();
            } catch (CloneNotSupportedException e) {
                e.printStackTrace();
            }
            return cloned;
        }
    }    //4. clone 메소드 호출 부분을 try 문으로 묶어서 CloneNotSupportedException을 처리
    
    public class Car {
        public String model;
        public Car(String model) {
            this.model = model;
        }
    }
    
    public class MemberExample {
        public static void main(String[] args) {
            Member original = new Member("홍길동", 25, new int[] {90, 90}, new Car("소나타"));
    
            Member cloned = original.getMember();    //복제 객체를 얻은 후에 참조 객체의 값을 변경
            cloned.scores[0] = 100;
            cloned.car.model = "그랜저";
    
            System.out.println("[복제 객체의 필드값]");
            System.out.println("name: " + cloned.name);
            System.out.println("age: " + cloned.age);
            System.out.print("scores: {");
            for(int i=0; i<cloned.scores.length; i++) {
                System.out.print(cloned.scores[i]);
                System.out.print((i==(cloned.scores.length-1))?"":",");
            }
    
            System.out.println("}");
            System.out.println("car: " + cloned.car.model);
    
            System.out.println();
    
            System.out.println("[원본 객체의 필드값]");
            System.out.println("name: " + original.name);
            System.out.println("age: " + original.age);
            System.out.print("scores: {");
            for(int i=0; i<original.scores.length; i++) {
                System.out.print(original.scores[i]);
                System.out.print((i==(original.scores.length-1))?"":",");
            }
            System.out.println("}");
            System.out.println("car: " + original.car.model);
        }
    }
    ```
    
    ```java
    [복제 객체의 필드값]
    name: 홍길동
    age: 25
    scores: {100,90}
    car: 그랜저
    
    [원본 객체의 필드값]
    name: 홍길동
    age: 25
    scores: {90,90}
    car: 소나타
    ```
    

### finalize 메소드

객체가 제거되기 전에 자동으로 호출되는 메소드, 객체 제거 명령문은 없음 객체가 참조를 잃어버리면 가비지 컬렉터가 자동으로 수거해감.

- 객체를 생성하면 힙(heap)에 저장됩니다.
    
    ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/e486b03b-40ef-4ddc-ad95-bb7a0a1bb8f1.png)
    
- 참조값을 잃은 객체는 객체는 더 이상 사용될 수 없습니다.
    
    ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/d7e5a43e-2d83-4a76-a4da-60e996f0f7dc.png)
    
- 가비지 컬렉터가 주기적으로 그런 객체들을 제거합니다.
    
    ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/4dd2a29a-0aba-4776-9edb-79af0b7c9750.png)
    

```java
public class Counter {
    private int no;

    public Counter(int no) {
        this.no = no;
    }

    @Override
    protected void finalize() throws Throwable {
        System.out.println(no + "번 객체의 finalize()가 실행됨");
    }
}

public class FinalizeExample {
    public static void main(String[] args) {
        Counter counter = null;
        for(int i=1; i<=50; i++) {
            counter = new Counter(i);
            counter = null;
            System.gc();
        }
    }
}
```

### getClass 메소드

객체가 속하는 클래스의 정보를 알아내는 메소드

- getClass 메소드를 호출합니다.
    
    ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/44ca164c-387d-45d2-b28b-a5f23258588f.png)
    
- 리턴된 Class 객체에 대해 get-메소드를 호출합니다.
    
    ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/d6cce676-131f-4c75-9512-922c8288867c.png)
    
    ![](5-4%20Object%2C%20Objects%20%ED%81%B4%EB%9E%98%EC%8A%A4%204081d90137a080a1b25ec2db2e8a3ab1/f49091a1-8bf9-4276-81f2-9b842cf8c4d3.png)
    

```java
import java.lang.reflect.Field;
import java.lang.reflect.Method;
class ObjectExample9 {
    public static void main(String args[]) {

        Rectangle obj = new Rectangle(10, 20);

        Class cls = obj.getClass();
        String name = cls.getName();
        System.out.println("클래스 이름: " + name);

        Class superCls = cls.getSuperclass();
        String superName = superCls.getName();
        System.out.println("슈퍼클래스 이름: " + superName);

        Field field[] = cls.getDeclaredFields();
        System.out.println("필드: ");
        for (int cnt = 0; cnt < field.length; cnt++)
            System.out.println("   " + field[cnt]);

        Method method[] = cls.getDeclaredMethods();
        System.out.println("메소드: ");
        for (int cnt = 0; cnt < method.length; cnt++)
            System.out.println("   " + method[cnt]);
    }
}

class Rectangle {
    int width, height;
    Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }
    int getArea() {
        return width * height;
    }
}
```

```
클래스 이름: goback2u.Rectangle
슈퍼클래스 이름: java.lang.Object
필드:
   int goback2u.Rectangle.width
   int goback2u.Rectangle.height
메소드:
   int goback2u.Rectangle.getArea()
```

### hashCode 메서드

객체 해시코드, 객체의 메모리 번지를 이용해서 해시코드를 만들어 리턴

```java
public class Key {
    public int number;

    public Key(int number) {
        this.number = number;
    }

    @Override
    public int hashCode() {
        return number;
    }
}

import java.util.HashMap;

public class KeyExample {
    public static void main(String[] args) {
        Object obj1 = new Object();
        Object obj2 = obj1;
        Object obj3 = new Object();

        System.out.println(obj1);
        System.out.println(obj1.hashCode());

        System.out.println(obj2);
        System.out.println(obj2.hashCode());

        System.out.println(obj3);
        System.out.println(obj3.hashCode());
    }
}
```

```
java.lang.Object@15db9742
366712642
java.lang.Object@15db9742
366712642
java.lang.Object@6d06d69c
1829164700
```

# Objects 클래스

| 리턴 타입 | 메소드(매개 변수) | 설명 |
| --- | --- | --- |
| int | compare(T a, T b, Comparator c) | 두 객체 a와 b를 Comparator를 사용해서 비교 |
| boolean | deepEquals(Object a, Object b) | 두 객체의 깊은 비교(배열의 항목까지 비교) |
| boolean | equals(Object a, Object b) | 두 객체의 얕은 비교(번지만 비교) |
| int | hash(Object… values) | 매개값이 저장된 배열의 해시코드 생성 |
| int | hashCode(Object o) | 객체의 해시코드 생성 |
| boolean | isNull(Object obj) | 객체가 null인지 조사 |
| boolean | nonNull(Object obj) | 객체가 null이 아닌지 조사 |
| T | requireNonNull(T obj) | 객체가 null인 경우 예외 발생 |
| T | requireNonNull(T obj, String message) | 객체가 null인 경우 예외 발생(주어진 예외 메시지 포함) |
| T | requireNonNull(T obj, Supplier messageSupplier) | 객체가 null인 경우 예외 발생(람다식이 만든 예외 메시지 포함 |
| String | toString(Object o) | 객체의 toString() 리턴값 리턴 |
| String | toString(Object o, String nullDefault) | 객체의 toString() 리턴값 리턴, 첫 번째 매개값이 null일 경우 두 번째 매개값 리턴 |

### 객체 비교 compare(T a, T b, Comparator c)

두 객체를 비교자로 비교해서 int 값을 리턴한다.

```java
import java.util.Comparator;
import java.util.Objects;

public class CompareExample {
    public static void main(String[] args) {
        Student s1 = new Student(1);
        Student s2 = new Student(1);
        Student s3 = new Student(2);

        int result = Objects.compare(s1, s2, new  StudentComparator());
        System.out.println(result);
        result = Objects.compare(s1, s3, new  StudentComparator());
        System.out.println(result);
    }

    static class Student {
        int sno;
        Student(int sno) {
            this.sno = sno;
        }
    }

    static class StudentComparator implements Comparator<Student> {
        @Override
        public int compare(Student a, Student b) {
            /*if(a.sno<b.sno) return -1;
            else if(a.sno == b.sno) return 0;
            else return 1;*/
            return Integer.compare(a.sno, b.sno);
        }
    }                                    0
}                                        -1
```

### 동등 비교 equals(), deepEquals()

두 객체의 동등을 비교, deepEquals()는 서로 다른 두 배열이 항목 값이 모두 같으면 true를 리턴

| a | b | Objects.equals(a, b) |
| --- | --- | --- |
| not null | not null | a.equals(b)의 리턴값 |
| null | not null | false |
| not null | null | false |
| null | null | true |

| a | b | Objects.deepEquals(a, b) |
| --- | --- | --- |
| not null(not array) | not null(not array) | a.equals(b) |
| not null(array) | not null(array) | Arrays.deepEquals(a, b) |
| null | not null | false |
| not null | null | false |
| null | null | true |

```java
import java.util.Arrays;
import java.util.Objects;

public class EqualsAndDeepEqualsExample {
    public static void main(String[] args) {
        Integer o1 = 1000;
        Integer o2 = 1000;
        System.out.println(Objects.equals(o1, o2));
        System.out.println(Objects.equals(o1, null));
        System.out.println(Objects.equals(null, o2));
        System.out.println(Objects.equals(null, null));
        System.out.println(Objects.deepEquals(o1, o2) + "\n");

        Integer[] arr1 = { 1, 2 };
        Integer[] arr2 = { 1, 2 };
        System.out.println(Objects.equals(arr1, arr2));
        System.out.println(Objects.deepEquals(arr1, arr2));
        System.out.println(Arrays.deepEquals(arr1, arr2));
        System.out.println(Objects.deepEquals(null, arr2));
        System.out.println(Objects.deepEquals(arr1, null));
        System.out.println(Objects.deepEquals(null, null));
    }
}
```

```
true
false
false
true
true

false
true
true
false
false
true
```

### 해시코드 생성 hash(), hashCode()

```java
import java.util.Objects;

public class HashCodeExample {
    public static void main(String[] args) {
        Student s1 = new Student(1, "홍길동");
        Student s2 = new Student(1, "홍길동");
        System.out.println(s1.hashCode());
        System.out.println(Objects.hashCode(s2));
    }

    static class Student {
        int sno;
        String name;
        Student(int sno, String name) {
            this.sno = sno;
            this.name = name;
        }
        @Override
        public int hashCode() {
            return Objects.hash(sno, name);
        }
    }
}
```

```
54151054
54151054
```

### 널 여부 조사 isNull(), nonNull(), requireNonNull()

```java
import java.util.Objects;

public class NullExample {
    public static void main(String[] args) {
        String str1 = "홍길동";
        String str2 = null;

        System.out.println(Objects.requireNonNull(str1));

        try {
            String name = Objects.requireNonNull(str2);
        } catch(Exception e) {
            System.out.println(e.getMessage());
        }

        try {
            String name = Objects.requireNonNull(str2, "이름이 없습니다.");
        } catch(Exception e) {
            System.out.println(e.getMessage());
        }

        try {
            String name = Objects.requireNonNull(str2, ()->"이름이 없다니깐요");
        } catch(Exception e) {
            System.out.println(e.getMessage());
        }
    }
}
```

```
홍길동
null
이름이 없습니다.
이름이 없다니깐요
```

### 객체 문자 정보 toString()

```java
import java.util.Objects;

public class ToStringExample {
    public static void main(String[] args) {
        String str1 = "홍길동";
        String str2 = null;

        System.out.println(Objects.toString(str1));
        System.out.println(Objects.toString(str2));
        System.out.println(Objects.toString(str2, "이름이 없습니다."));
    }
}
```

```
홍길동
null
이름이 없습니다.
```