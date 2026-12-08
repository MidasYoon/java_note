# 9-2. 표준 API의 함수적 인터페이스

<aside>

- 함수적 인터페이스(functional interface)는 java.util.function 표준 API 패키지로 제공됨
    - 목적 : 메서드 또는 생성자의 매개 타입으로 사용되어 람다식을 대입할 수 있도록 하기 위해
    - 자바 8부터 추가되거나 변경된 API에서 함수적 인터페이스들을 매개 타입으로 많이 사용

</aside>

## 함수적 인터페이스의 종류

- 구분 : 인터페이스에 선언된 추상 메서드의 매개값과 리턴값의 유무에 따라 크게 Consumer, Supplier, Function, Operator, Predicate로 구분

    | 종류 | 추상 메서드 특징 | 매개값과 리턴값 |
    | --- | --- | --- |
    | Consumer | 매개값은 있고, 리턴값은 없음 | 매개값 → Consumer |
    | Supplier | 매개값은 없고, 리턴값은 있음 | Supplier → 리턴값 |
    | Function | 매개값도 있고, 리턴값도 있음, 주로 매개값을 리턴값으로 매핑(타입 변환) | 매개값 → Function → 리턴값 |
    | Operator | 매개값도 있고, 리턴값도 있음, 주로 매개값을 연산하고 결과를 리턴 | 매개값 → Operator → 리턴값 |
    | Predicate | 매개값은 있고, 리턴 타입은 boolean, 매개값을 조사해서 true/false를 리턴 | 매개값 → Predicate → boolean |

### Consumer 함수적 인터페이스

- 특징 : 리턴값이 없는 accept() 메서드를 가짐
    - accept() 메서드는 단지 매개값을 소비(사용만 할 뿐 리턴값이 없음)하는 역할만 함

        ```text
        매개값 → XXXConsumer
        ```

- 매개변수의 타입과 수에 따른 분류

    | 인터페이스명 | 추상 메서드 | 설명 |
    | --- | --- | --- |
    | `Consumer<T>` | `void accept(T t)` | 객체 T를 받아 소비 |
    | `BiConsumer<T, U>` | `void accept(T t, U u)` | 객체 T와 U를 받아 소비 |
    | `DoubleConsumer` | `void accept(double value)` | double 값을 받아 소비 |
    | `IntConsumer` | `void accept(int value)` | int 값을 받아 소비 |
    | `LongConsumer` | `void accept(long value)` | long 값을 받아 소비 |
    | `ObjDoubleConsumer<T>` | `void accept(T t, double value)` | 객체 T와 double 값을 받아 소비 |
    | `ObjIntConsumer<T>` | `void accept(T t, int value)` | 객체 T와 int 값을 받아 소비 |
    | `ObjLongConsumer<T>` | `void accept(T t, long value)` | 객체 T와 long 값을 받아 소비 |

    ```java
    // accept() 메서드는 매개값으로 T 객체 하나를 가지므로 람다식도 한 개의 매개변수를 사용
    Consumer<String> consumer = t -> { t를 소비하는 실행문; };

    // accept() 메서드는 매개값으로 T와 U 두 개의 객체를 가지므로 람다식도 두 개의 매개변수를 사용
    BiConsumer<String, String> consumer = (t, u) -> { t와 u를 소비하는 실행문; }

    // accept() 메서드는 매개값으로 double 하나를 가지므로 람다식도 한 개의 매개변수를 사용
    DoubleConsumer consumer = d -> { d를 소비하는 실행문; }

    // accept() 메서드는 매개값으로 T 객체와 int 값 두 개를 가지기 때문에 람다식도 두 개의 매개변수를 사용
    ObjIntConsumer<String> consumer = (t, i) -> { t와 i를 소비하는 실행문; }
    ```

```java
// 파일: ConsumerExample.java
// Consumer 함수적 인터페이스
import java.util.function.BiConsumer;
import java.util.function.Consumer;
import java.util.function.DoubleConsumer;
import java.util.function.ObjIntConsumer;

public class ConsumerExample {
    public static void main(String[] args) {
        Consumer<String> consumer = t -> System.out.println(t + "8"); // ★ 매개값 t 하나를 받아 소비(리턴값 없음)
        consumer.accept("java");

        BiConsumer<String, String> biConsumer = (t, u) -> System.out.println(t + u); // ★ 매개값 t, u 두 개를 받아 소비
        biConsumer.accept("Java", "8");

        DoubleConsumer doubleConsumer = d -> System.out.println("Java" + d);
        doubleConsumer.accept(8.0); // ★ d는 고정적으로 double 타입 → "Java8.0"

        ObjIntConsumer<String> objIntConsumer = (t, i) -> System.out.println(t + i);
        objIntConsumer.accept("Java", 8); // ★ t는 String, i는 고정적으로 int 타입
    }
}
```

↳ 실행 결과

```text
java8
Java8
Java8.0
Java8
```

### Supplier 함수적 인터페이스

- 특징 : 매개변수가 없고 리턴값이 있는 getXXX() 메서드를 가짐
    - getXXX() 메서드는 실행 후 호출한 곳으로 데이터를 리턴(공급)하는 역할을 함

        ```text
        Supplier → 리턴값
        ```

- 리턴 타입에 따른 분류

    | 인터페이스명 | 추상 메서드 | 설명 |
    | --- | --- | --- |
    | `Supplier<T>` | `T get()` | T 객체를 리턴 |
    | `BooleanSupplier` | `boolean getAsBoolean()` | boolean 값을 리턴 |
    | `DoubleSupplier` | `double getAsDouble()` | double 값을 리턴 |
    | `IntSupplier` | `int getAsInt()` | int 값을 리턴 |
    | `LongSupplier` | `long getAsLong()` | long 값을 리턴 |

    ```java
    // get() 메서드가 매개값을 가지지 않으므로 람다식도 ()를 사용
    // 람다식의 중괄호 {}는 반드시 한 개의 T 객체를 리턴
    Supplier<String> supplier = () -> { ...; return "문자열"; }
    
    // getAsInt() 메서드가 매개값을 가지지 않으므로 람다식도 ()를 사용
    // 람다식의 중괄호 {}는 반드시 int 값을 리턴
    IntSupplier supplier = () -> { ...; return int값; }
    ```

```java
// 파일: SupplierExample.java
// Supplier 함수적 인터페이스
import java.util.function.IntSupplier;

public class SupplierExample {
    public static void main(String[] args) {
        // ★ 람다식: 매개값 없이 1~6 중 하나의 int 값을 리턴(공급)
        IntSupplier intSupplier = () -> {
            int num = (int) (Math.random() * 6) + 1;
            return num;
        };

        int num = intSupplier.getAsInt(); // ★ getAsInt() 호출 → 람다식의 중괄호 {}가 실행됨
        System.out.println("눈의 수: " + num);
    }
}
```

↳ 실행 결과

```text
눈의 수: 3
```

> 실행할 때마다 값이 달라질 수 있음

### Function 함수적 인터페이스

- 특징 : 매개값과 리턴값이 있는 applyXXX() 메서드를 가짐
    - applyXXX() 메서드는 매개값을 리턴값으로 매핑(타입 변환)하는 역할을 함

        ```text
        매개값 → Function → 리턴값
        ```

- 매개변수 타입과 리턴 타입에 따른 분류

    | 인터페이스명 | 추상 메서드 | 설명 |
    | --- | --- | --- |
    | `Function<T, R>` | `R apply(T t)` | 객체 T를 객체 R로 매핑 |
    | `BiFunction<T, U, R>` | `R apply(T t, U u)` | 객체 T와 U를 객체 R로 매핑 |
    | `DoubleFunction<R>` | `R apply(double value)` | double을 객체 R로 매핑 |
    | `IntFunction<R>` | `R apply(int value)` | int를 객체 R로 매핑 |
    | `IntToDoubleFunction` | `double applyAsDouble(int value)` | int를 double로 매핑 |
    | `IntToLongFunction` | `long applyAsLong(int value)` | int를 long으로 매핑 |
    | `LongToDoubleFunction` | `double applyAsDouble(long value)` | long을 double로 매핑 |
    | `LongToIntFunction` | `int applyAsInt(long value)` | long을 int로 매핑 |
    | `ToDoubleBiFunction<T, U>` | `double applyAsDouble(T t, U u)` | 객체 T와 U를 double로 매핑 |
    | `ToDoubleFunction<T>` | `double applyAsDouble(T value)` | 객체 T를 double로 매핑 |
    | `ToIntBiFunction<T, U>` | `int applyAsInt(T t, U u)` | 객체 T와 U를 int로 매핑 |
    | `ToIntFunction<T>` | `int applyAsInt(T value)` | 객체 T를 int로 매핑 |
    | `ToLongBiFunction<T, U>` | `long applyAsLong(T t, U u)` | 객체 T와 U를 long으로 매핑 |
    | `ToLongFunction<T>` | `long applyAsLong(T value)` | 객체 T를 long으로 매핑 |

    ```java
    // apply() 메서드는 매개값으로 T 객체 하나를 가지므로 람다식도 한 개의 매개변수를 사용
    // apply() 메서드의 리턴 타입이 R이므로 람다식 중괄호 {}의 리턴값은 R 객체
    Function<Student, String> function = t -> { return t.getName(); }
    // 또는
    Function<Student, String> function = t -> t.getName();

    // applyAsInt() 메서드는 매개값으로 T 객체 하나를 가지므로 람다식도 한 개의 매개변수를 사용
    // applyAsInt() 메서드의 리턴 타입이 int이므로 람다식 중괄호 {}의 리턴값은 int
    ToIntFunction<Student> function = t -> { return t.getScore(); }
    // 또는
    ToIntFunction<Student> function = t -> t.getScore();
    ```

```java
// 파일: Student.java
// Student 클래스
public class Student {
    private String name;
    private int englishScore;
    private int mathScore;

    public Student(String name, int englishScore, int mathScore) {
        this.name = name;
        this.englishScore = englishScore;
        this.mathScore = mathScore;
    }

    public String getName() { return name; }
    public int getEnglishScore() { return englishScore; }
    public int getMathScore() { return mathScore; }
}
```

> 💡 `List<Student>`는 Student 객체를 순서대로 저장하는 컬렉션이고, `Arrays.asList(...)`는 매개값으로 준 객체들을 저장한 List를 만든다. 10-1에서 배운다. 아래 그림처럼 인덱스 0, 1에 Student 객체가 저장되고, 향상된 for문으로 하나씩 꺼낼 수 있다.

![](9-2-%ED%91%9C%EC%A4%80-API%EC%9D%98-%ED%95%A8%EC%88%98%EC%A0%81-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4/01-list-%EC%BB%AC%EB%A0%89%EC%85%98-%EA%B5%AC%EC%A1%B0.jpg)

```java
// 파일: FunctionExample1.java
// Function 함수적 인터페이스
import java.util.Arrays;
import java.util.List;
import java.util.function.Function;
import java.util.function.ToIntFunction;

public class FunctionExample1 {
    private static List<Student> list = Arrays.asList(
            new Student("홍길동", 90, 96),
            new Student("한별솔", 95, 93)
    );

    // ★ Function<Student, String> 매개변수 → 호출할 때 매개값으로 람다식을 대입할 수 있음
    public static void printString(Function<Student, String> function) {
        for (Student student : list) { // list에 저장된 항목 수만큼 루핑
            System.out.print(function.apply(student) + " "); // ★ 람다식 실행: Student → String
        }
        System.out.println();
    }

    public static void printInt(ToIntFunction<Student> function) {
        for (Student student : list) { // list에 저장된 항목 수만큼 루핑
            System.out.print(function.applyAsInt(student) + " "); // ★ 람다식 실행: Student → int
        }
        System.out.println();
    }

    public static void main(String[] args) {
        System.out.println("[학생 이름]");
        printString(t -> t.getName()); // ★ printString()의 function 매개변수에 람다식 대입

        System.out.println("[영어 점수]");
        printInt(t -> t.getEnglishScore());

        System.out.println("[수학 점수]");
        printInt(t -> t.getMathScore());
    }
}
```

↳ 실행 결과

```text
[학생 이름]
홍길동 한별솔 
[영어 점수]
90 95 
[수학 점수]
96 93 
```

---

```java
// 파일: Student.java
// Student 클래스
public class Student {
    private String name;
    private int englishScore;
    private int mathScore;

    public Student(String name, int englishScore, int mathScore) {
        this.name = name;
        this.englishScore = englishScore;
        this.mathScore = mathScore;
    }

    public String getName() { return name; }
    public int getEnglishScore() { return englishScore; }
    public int getMathScore() { return mathScore; }
}
```

![](9-2-%ED%91%9C%EC%A4%80-API%EC%9D%98-%ED%95%A8%EC%88%98%EC%A0%81-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4/01-list-%EC%BB%AC%EB%A0%89%EC%85%98-%EA%B5%AC%EC%A1%B0.jpg)

```java
// 파일: FunctionExample2.java
// Function 함수적 인터페이스
import java.util.Arrays;
import java.util.List;
import java.util.function.ToIntFunction;

public class FunctionExample2 {
    private static List<Student> list = Arrays.asList(
            new Student("홍길동", 90, 96),
            new Student("한별솔", 95, 93)
    );

    public static double avg(ToIntFunction<Student> function) { // ★ ToIntFunction<Student> 인스턴스 대입
        int sum = 0;
        for (Student student : list) {
            sum += function.applyAsInt(student); // ★ 람다식 실행: Student → 점수(int)
        }
        double avg = (double) sum / list.size();
        return avg;
    }

    public static void main(String[] args) {
        double englishAvg = avg(s -> s.getEnglishScore()); // ★ (90 + 95) / 2 = 92.5
        System.out.println("영어 평균 점수: " + englishAvg);

        double mathAvg = avg(s -> s.getMathScore()); // ★ (96 + 93) / 2 = 94.5
        System.out.println("수학 평균 점수: " + mathAvg);
    }
}
```

↳ 실행 결과

```text
영어 평균 점수: 92.5
수학 평균 점수: 94.5
```

### Operator 함수적 인터페이스

- 특징 : Function과 동일하게 매개변수와 리턴값이 있는 applyXXX() 메서드를 가짐
    - applyXXX() 메서드들은 매개값을 이용해서 연산을 수행한 후 동일한 타입으로 리턴값을 제공하는 역할을 함

        ```text
        매개값 → Operator → 리턴값
        ```

- 매개변수의 타입과 수에 따른 분류

    | 인터페이스명 | 추상 메서드 | 설명 |
    | --- | --- | --- |
    | `BinaryOperator<T>` | `BiFunction<T, U, R>`의 하위 인터페이스 | T와 U를 연산한 후 R 리턴 |
    | `UnaryOperator<T>` | `Function<T, R>`의 하위 인터페이스 | T를 연산한 후 R 리턴 |
    | `DoubleBinaryOperator` | `double applyAsDouble(double, double)` | 두 개의 double 연산 |
    | `DoubleUnaryOperator` | `double applyAsDouble(double)` | 한 개의 double 연산 |
    | `IntBinaryOperator` | `int applyAsInt(int, int)` | 두 개의 int 연산 |
    | `IntUnaryOperator` | `int applyAsInt(int)` | 한 개의 int 연산 |
    | `LongBinaryOperator` | `long applyAsLong(long, long)` | 두 개의 long 연산 |
    | `LongUnaryOperator` | `long applyAsLong(long)` | 한 개의 long 연산 |

    > 실제 선언은 `BinaryOperator<T> extends BiFunction<T, T, T>`, `UnaryOperator<T> extends Function<T, T>`이다. 즉 매개값과 리턴값이 모두 같은 T 타입이다(그래서 "동일한 타입으로 리턴값을 제공"한다).

    ```java
    // applyAsInt() 메서드는 매개값으로 두 개의 int를 가지므로 람다식도 두 개의 int 매개변수 a와 b를 사용
    // applyAsInt() 메서드의 리턴 타입이 int이므로 람다식의 중괄호 {}의 리턴값은 int
    IntBinaryOperator operator = (a, b) -> { ...; return int값; }
    ```

```java
// 파일: OperatorExample.java
// Operator 함수적 인터페이스
import java.util.function.IntBinaryOperator;

public class OperatorExample {
    private static int[] scores = { 92, 95, 87 };

    public static int maxOrMin(IntBinaryOperator operator) {
        int result = scores[0];
        for (int score : scores) {
            result = operator.applyAsInt(result, score); // ★ 람다식 {} 실행: 지금까지의 결과와 다음 점수를 연산
        }
        return result;
    }

    public static void main(String[] args) {
        // 최대값 얻기
        int max = maxOrMin(
                (a, b) -> { // ★ 람다식(큰값 리턴)
                    if (a >= b) return a;
                    else return b;
                }
        );
        System.out.println("최대값: " + max);

        // 최소값 얻기
        int min = maxOrMin(
                (a, b) -> { // ★ 람다식(작은값 리턴)
                    if (a <= b) return a;
                    else return b;
                }
        );
        System.out.println("최소값: " + min);
    }
}
```

↳ 실행 결과

```text
최대값: 95
최소값: 87
```

### Predicate 함수적 인터페이스

- 특징 : 매개변수와 boolean 리턴값이 있는 testXXX() 메서드를 가짐
    - testXXX() 메서드들은 매개값을 조사해서 true 또는 false를 리턴하는 역할을 함

        ```text
        매개값 → Predicate → boolean
        ```

- 매개변수 타입과 수에 따른 분류

    | 인터페이스명 | 추상 메서드 | 설명 |
    | --- | --- | --- |
    | `Predicate<T>` | `boolean test(T t)` | 객체 T를 조사 |
    | `BiPredicate<T, U>` | `boolean test(T t, U u)` | 객체 T와 U를 비교 조사 |
    | `DoublePredicate` | `boolean test(double value)` | double 값을 조사 |
    | `IntPredicate` | `boolean test(int value)` | int 값을 조사 |
    | `LongPredicate` | `boolean test(long value)` | long 값을 조사 |

    ```java
    // test() 메서드는 매개값으로 T 객체 하나를 가지므로 람다식도 한 개의 매개변수를 사용
    // test() 메서드의 리턴 타입이 boolean이므로 람다식 중괄호 {}의 리턴값은 boolean
    Predicate<Student> predicate = t -> { return t.getSex().equals("남자"); }
    // 또는
    Predicate<Student> predicate = t -> t.getSex().equals("남자");
    ```

```java
// 파일: Student.java
// Student 클래스
public class Student {
    private String name;
    private String sex;
    private int score;

    public Student(String name, String sex, int score) {
        this.name = name;
        this.sex = sex;
        this.score = score;
    }

    public String getSex() { return sex; }
    public int getScore() { return score; }
}
```

```java
// 파일: PredicateExample.java
// Predicate 함수적 인터페이스
import java.util.Arrays;
import java.util.List;
import java.util.function.Predicate;

public class PredicateExample {
    private static List<Student> list = Arrays.asList(
            new Student("홍길동", "남자", 90),
            new Student("김순희", "여자", 90),
            new Student("감자바", "남자", 95),
            new Student("박한나", "여자", 92)
    );

    public static double avg(Predicate<Student> predicate) { // ★ Predicate<Student> 인스턴스 대입
        int count = 0, sum = 0;
        for (Student student : list) {
            if (predicate.test(student)) { // ★ 람다식 실행: 조건에 맞는 학생이면 true
                count++;
                sum += student.getScore();
            }
        }
        return (double) sum / count;
    }

    public static void main(String[] args) {
        double maleAvg = avg(t -> t.getSex().equals("남자")); // ★ (90 + 95) / 2 = 92.5
        System.out.println("남자 평균 점수: " + maleAvg);

        double femaleAvg = avg(t -> t.getSex().equals("여자")); // ★ (90 + 92) / 2 = 91.0
        System.out.println("여자 평균 점수: " + femaleAvg);
    }
}
```

↳ 실행 결과

```text
남자 평균 점수: 92.5
여자 평균 점수: 91.0
```

## 디폴트 메서드와 정적 메서드

- java.util.function 패키지의 함수적 인터페이스는 하나 이상의 디폴트 및 정적 메서드를 가지고 있음
    - 디폴트 및 정적 메서드는 추상 메서드가 아니기 때문에 함수적 인터페이스에 선언되어도 여전히 함수적 인터페이스의 성질을 잃지 않음
    - 여기서 함수적 인터페이스 성질이란 하나의 추상 메서드를 가지고 있고, 람다식으로 익명 구현 객체를 생성할 수 있는 것을 말함

### andThen()과 compose() 디폴트 메서드

- andThen(), compose()
    - Consumer, Function, Operator 종류의 함수적 인터페이스가 가지고 있는 디폴트 메서드
    - 두 개의 함수적 인터페이스를 순차적으로 연결하고, 첫 번째 처리 결과를 두 번째 매개값으로 제공해서 최종 결과값을 얻을 때 사용

    | 메서드 | 처리 순서 | 그림 |
    | --- | --- | --- |
    | andThen() | 호출한 인터페이스부터 처리 | ![](9-2-%ED%91%9C%EC%A4%80-API%EC%9D%98-%ED%95%A8%EC%88%98%EC%A0%81-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4/02-andThen-%EC%97%B0%EA%B2%B0.jpg) |
    | compose() | 매개값으로 준 인터페이스부터 처리 | ![](9-2-%ED%91%9C%EC%A4%80-API%EC%9D%98-%ED%95%A8%EC%88%98%EC%A0%81-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4/03-compose-%EC%97%B0%EA%B2%B0.jpg) |

    | 종류 | 함수적 인터페이스 | andThen() | compose() |
    | --- | --- | --- | --- |
    | Consumer | `Consumer<T>` | O | |
    | Consumer | `BiConsumer<T, U>` | O | |
    | Consumer | `DoubleConsumer` | O | |
    | Consumer | `IntConsumer` | O | |
    | Consumer | `LongConsumer` | O | |
    | Function | `Function<T, R>` | O | O |
    | Function | `BiFunction<T, U, R>` | O | |
    | Operator | `BinaryOperator<T>` | O | |
    | Operator | `DoubleUnaryOperator` | O | O |
    | Operator | `IntUnaryOperator` | O | O |
    | Operator | `LongUnaryOperator` | O | O |

    > 표에는 없지만 `UnaryOperator<T>`도 `Function<T, T>`를 상속하므로 andThen()과 compose()를 모두 가진다.

- Consumer의 순차적 연결
    - Consumer 종류의 함수적 인터페이스는 처리 결과를 리턴하지 않기 때문에 andThen() 디폴트 메서드는 함수적 인터페이스의 호출 순서만 정함

    ```java
    // 파일: Address.java
    // 주소 클래스
    public class Address {
        private String country;
        private String city;

        public Address(String country, String city) {
            this.country = country;
            this.city = city;
        }

        public String getCountry() { return country; }
        public String getCity() { return city; }
    }
    ```

    ```java
    // 파일: Member.java
    // 회원 클래스
    public class Member {
        private String name;
        private String id;
        private Address address;

        public Member(String name, String id, Address address) {
            this.name = name;
            this.id = id;
            this.address = address;
        }

        public String getName() { return name; }
        public String getId() { return id; }
        public Address getAddress() { return address; }
    }
    ```

    ```java
    // 파일: ConsumerAndThenExample.java
    // Consumer의 순차적 연결
    import java.util.function.Consumer;

    public class ConsumerAndThenExample {
        public static void main(String[] args) {
            Consumer<Member> consumerA = (m) -> {
                System.out.println("consumerA: " + m.getName());
            };

            Consumer<Member> consumerB = (m) -> {
                System.out.println("consumerB: " + m.getId());
            };

            Consumer<Member> consumerAB = consumerA.andThen(consumerB); // ★ consumerA를 실행한 다음 consumerB를 실행
            consumerAB.accept(new Member("홍길동", "hong", null));
        }
    }
    ```

    ↳ 실행 결과

    ```text
    consumerA: 홍길동
    consumerB: hong
    ```

- Function의 순차적 연결
    - Function과 Operator 종류의 함수적 인터페이스는 먼저 실행한 함수적 인터페이스의 결과를 다음 함수적 인터페이스의 매개값으로 넘겨주고, 최종 처리 결과를 리턴

        ![](9-2-%ED%91%9C%EC%A4%80-API%EC%9D%98-%ED%95%A8%EC%88%98%EC%A0%81-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4/04-Function-%EC%88%9C%EC%B0%A8%EC%A0%81-%EC%97%B0%EA%B2%B0.jpg)

    ```java
    // 파일: Address.java
    // 주소 클래스
    public class Address {
        private String country;
        private String city;

        public Address(String country, String city) {
            this.country = country;
            this.city = city;
        }

        public String getCountry() { return country; }
        public String getCity() { return city; }
    }
    ```

    ```java
    // 파일: Member.java
    // 회원 클래스
    public class Member {
        private String name;
        private String id;
        private Address address;

        public Member(String name, String id, Address address) {
            this.name = name;
            this.id = id;
            this.address = address;
        }

        public String getName() { return name; }
        public String getId() { return id; }
        public Address getAddress() { return address; }
    }
    ```

    ```java
    // 파일: FunctionAndThenComposeExample.java
    // Function의 순차적 연결
    import java.util.function.Function;

    public class FunctionAndThenComposeExample {
        public static void main(String[] args) {
            Function<Member, Address> functionA;
            Function<Address, String> functionB;
            Function<Member, String> functionAB;
            String city;

            functionA = (m) -> m.getAddress();
            functionB = (a) -> a.getCity();

            functionAB = functionA.andThen(functionB); // ★ functionA의 결과(Address)를 functionB의 매개값으로 넘김
            city = functionAB.apply(
                    new Member("홍길동", "hong", new Address("한국", "서울"))
            );
            System.out.println("거주 도시: " + city);

            functionAB = functionB.compose(functionA); // ★ compose()는 매개값인 functionA를 먼저 실행
            city = functionAB.apply(
                    new Member("홍길동", "hong", new Address("한국", "서울"))
            );
            System.out.println("거주 도시: " + city);
        }
    }
    ```

    ↳ 실행 결과

    ```text
    거주 도시: 서울
    거주 도시: 서울
    ```

### and(), or(), negate() 디폴트 메서드와 isEqual() 정적 메서드

- and(), or(), negate()
    - Predicate 종류의 함수적 인터페이스가 가지고 있는 디폴트 메서드
    - 각각 논리 연산자인 `&&`, `||`, `!`과 대응

    | 메서드 | 설명 |
    | --- | --- |
    | and() | 두 Predicate가 모두 true를 리턴하면 최종적으로 true를 리턴하는 Predicate를 생성 |
    | or() | 두 Predicate 중 하나만 true를 리턴하더라도 최종적으로 true를 리턴하는 Predicate를 생성 |
    | negate() | 원래 Predicate의 결과가 true이면 false로, false이면 true를 리턴하는 새로운 Predicate를 생성 |

    | 종류 | 함수적 인터페이스 | and() | or() | negate() |
    | --- | --- | --- | --- | --- |
    | Predicate | `Predicate<T>` | O | O | O |
    | Predicate | `BiPredicate<T, U>` | O | O | O |
    | Predicate | `DoublePredicate` | O | O | O |
    | Predicate | `IntPredicate` | O | O | O |
    | Predicate | `LongPredicate` | O | O | O |

    ```java
    // 파일: PredicateAndOrNegateExample.java
    // Predicate 간의 논리 연산
    import java.util.function.IntPredicate;

    public class PredicateAndOrNegateExample {
        public static void main(String[] args) {
            // 2의 배수 검사
            IntPredicate predicateA = a -> a % 2 == 0;

            // 3의 배수 검사
            IntPredicate predicateB = (a) -> a % 3 == 0;

            IntPredicate predicateAB;
            boolean result;

            // and()
            predicateAB = predicateA.and(predicateB); // ★ &&와 대응: 9는 2의 배수가 아니므로 false
            result = predicateAB.test(9);
            System.out.println("9는 2와 3의 배수입니까? " + result);

            // or()
            predicateAB = predicateA.or(predicateB); // ★ ||와 대응: 9는 3의 배수이므로 true
            result = predicateAB.test(9);
            System.out.println("9는 2 또는 3의 배수입니까? " + result);

            // negate()
            predicateAB = predicateA.negate(); // ★ !와 대응: 2의 배수가 아니면 true
            result = predicateAB.test(9);
            System.out.println("9는 홀수입니까? " + result);
        }
    }
    ```

    ↳ 실행 결과

    ```text
    9는 2와 3의 배수입니까? false
    9는 2 또는 3의 배수입니까? true
    9는 홀수입니까? true
    ```

- isEqual() 정적 메서드
    - Predicate 종류의 함수적 인터페이스가 가지고 있는 정적 메서드
    - test() 매개값인 sourceObject와 isEqual()의 매개값인 targetObject를 java.util.Objects 클래스의 equals()의 매개값으로 제공하고, Objects.equals(sourceObject, targetObject)의 리턴값을 얻어 새로운 `Predicate<T>`를 생성

        ```java
        Predicate<Object> predicate = Predicate.isEqual(targetObject);
        boolean result = predicate.test(sourceObject); // ★ 동등 비교: Objects.equals(sourceObject, targetObject) 실행
        ```

    - Objects.equals(sourceObject, targetObject)의 리턴값

        | sourceObject | targetObject | 리턴값 |
        | --- | --- | --- |
        | null | null | true |
        | not null | null | false |
        | null | not null | false |
        | not null | not null | sourceObject.equals(targetObject)의 리턴값 |

        > 실제 JDK의 isEqual()은 targetObject가 null이면 `Objects.isNull(sourceObject)`, 아니면 `targetObject.equals(sourceObject)`로 비교한다. 즉 마지막 행은 `targetObject.equals(sourceObject)`이고, equals()가 대칭으로 구현되어 있으면 결과는 표와 같다.

    ```java
    // 파일: PredicateIsEqualExample.java
    // isEqual() 정적 메서드
    import java.util.function.Predicate;

    public class PredicateIsEqualExample {
        public static void main(String[] args) {
            Predicate<String> predicate;

            // ★ isEqual()의 매개값이 targetObject, test()의 매개값이 sourceObject
            predicate = Predicate.isEqual(null);
            System.out.println("null, null: " + predicate.test(null));

            predicate = Predicate.isEqual("Java8");
            System.out.println("null, Java8: " + predicate.test(null));

            predicate = Predicate.isEqual(null);
            System.out.println("Java8, null: " + predicate.test("Java8"));

            predicate = Predicate.isEqual("Java8");
            System.out.println("Java8, Java8: " + predicate.test("Java8")); // ★ 둘 다 not null → "Java8".equals("Java8") = true

            predicate = Predicate.isEqual("Java8");
            System.out.println("Java7, Java8: " + predicate.test("Java7"));
        }
    }
    ```

    ↳ 실행 결과

    ```text
    null, null: true
    null, Java8: false
    Java8, null: false
    Java8, Java8: true
    Java7, Java8: false
    ```

### minBy(), maxBy() 정적 메서드

- minBy(), maxBy()
    - `BinaryOperator<T>` 함수적 인터페이스가 가지고 있는 정적 메서드
    - 매개값으로 제공되는 Comparator를 이용해서 최대 T와 최소 T를 얻는 `BinaryOperator<T>`를 리턴

    | 리턴 타입 | 정적 메서드 |
    | --- | --- |
    | `BinaryOperator<T>` | `minBy(Comparator<? super T> comparator)` |
    | `BinaryOperator<T>` | `maxBy(Comparator<? super T> comparator)` |

- `Comparator<T>`
    - o1과 o2를 비교해서 o1이 작으면 음수를, o1과 o2가 동일하면 0을, o1이 크면 양수를 리턴하는 compare() 메서드가 선언되어 있음

    ```java
    @FunctionalInterface
    public interface Comparator<T> {
        public int compare(T o1, T o2);
    }
    ```

    ```java
    // Comparator<T>를 타겟 타입으로 하는 람다식의 작성
    (o1, o2) -> { ...; return int값; }

    // o1과 o2가 int 타입이라면 Integer.compare(int, int) 메서드를 이용할 수 있음
    (o1, o2) -> Integer.compare(o1, o2);
    ```

```java
// 파일: Fruit.java
// 과일 클래스
public class Fruit {
    public String name;
    public int price;

    public Fruit(String name, int price) {
        this.name = name;
        this.price = price;
    }
}
```

```java
// 파일: OperatorMinByMaxByExample.java
// minBy(), maxBy() 정적 메서드
import java.util.function.BinaryOperator;

public class OperatorMinByMaxByExample {
    public static void main(String[] args) {
        BinaryOperator<Fruit> binaryOperator;
        Fruit fruit;

        // ★ minBy(): Comparator로 비교해서 작은 쪽(값이 낮은 과일)을 리턴하는 BinaryOperator
        binaryOperator = BinaryOperator.minBy((f1, f2) -> Integer.compare(f1.price, f2.price));
        fruit = binaryOperator.apply(new Fruit("딸기", 6000), new Fruit("수박", 10000));
        System.out.println(fruit.name);

        // ★ maxBy(): 큰 쪽(값이 높은 과일)을 리턴
        binaryOperator = BinaryOperator.maxBy((f1, f2) -> Integer.compare(f1.price, f2.price));
        fruit = binaryOperator.apply(new Fruit("딸기", 6000), new Fruit("수박", 10000));
        System.out.println(fruit.name);
    }
}
```

↳ 실행 결과

```text
딸기
수박
```
