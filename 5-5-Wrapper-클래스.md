# 5-5. Wrapper 클래스

프리미티브 타입의 데이터를 감싸는 역할을 하는 클래스

| 클래스 이름 | 해당 프리미티브 타입 |
| --- | --- |
| Byte | byte |
| Short | short |
| **Integer** (이름에 주의) | int |
| Long | long |
| **Character** (이름에 주의) | char |
| Float | float |
| Double | double |
| Boolean | boolean |

![](5-5-Wrapper-%ED%81%B4%EB%9E%98%EC%8A%A4/fd77662f-819e-4c10-a472-57e3350ef17a.png)

### 박싱과 언박싱

![](5-5-Wrapper-%ED%81%B4%EB%9E%98%EC%8A%A4/3b74627f-9c92-4689-a580-12bf1f75eac8.png)

```java
Integer obj = new Integer(12000); // Boxing
int num = obj.intValue(); // Unboxing
```

> new Integer(...) 같은 Wrapper 클래스의 생성자는 Java 9부터 사용을 권장하지 않는다(deprecated). 컴파일할 때 경고가 나올 수 있으며, 지금은 Integer.valueOf(...)나 아래 「자동 Boxing과 자동 Unboxing」을 쓴다.

- 박싱 : 기본 타입의 값을 래퍼 객체로 만드는 과정
    - 기본 타입의 값을 줄 경우
        
        ![](5-5-Wrapper-%ED%81%B4%EB%9E%98%EC%8A%A4/0a72c998-8800-47f9-88fb-ee5a6f62d9dd.png)
        
        ```java
        Byte obj = new Byte((byte) 10);
        Character obj = new Character('가');
        Short obj = new Short((short) 100);
        Integer obj = new Integer(1000);
        Long obj = new Long(10000);
        Float obj = new Float(2.5F);
        Double obj = new Double(3.5);
        Boolean obj = new Boolean(true);
        ```
        
        ```java
        // Wrapper 클래스의 사용 예
        class WrapperExample1 {
            public static void main(String[] args) {
                Integer obj1 = new Integer(12); // ★ 기본 타입 값 12를 Integer 객체로 박싱
                Integer obj2 = new Integer(7);
                int sum = obj1.intValue() + obj2.intValue(); // ★ intValue()로 꺼낸 12 + 7 = 19
                System.out.println(sum);
            }
        }
        ```
        
        ↳ 실행 결과
        
        ```text
        19
        ```
        
    - 문자열을 줄 경우
        
        ![](5-5-Wrapper-%ED%81%B4%EB%9E%98%EC%8A%A4/9cf800e8-efd8-4426-a632-4f6c67eef21b.png)
        
        ```java
        Byte obj = new Byte("10");
        // Character는 없음
        Short obj = new Short("100");
        Integer obj = new Integer("1000");
        Long obj = new Long("10000");
        Float obj = new Float("2.5F");
        Double obj = new Double("3.5");
        Boolean obj = new Boolean("true");
        ```
        
        ```java
        // Wrapper 클래스의 문자열 파라미터를 받는 생성자 사용 예
        class WrapperExample2 {
            public static void main(String[] args) {
                int total = 0;
                for (int cnt = 0; cnt < args.length; cnt++) {
                    Integer obj = new Integer(args[cnt]); // ★ 문자열 "10", "20", "30"으로 Integer 객체 생성
                    total += obj.intValue();
                }
                System.out.println(total);
            }
        }
        ```
        
        ↳ 실행 결과 (java WrapperExample2 10 20 30 실행 시)
        
        ```text
        60
        ```
        
- 언박싱 : 래퍼 객체 안에 있는 기본 타입의 값을 얻어내는 과정
    
    
    | 타입 | 언박싱 코드 | 타입 | 언박싱 코드 |
    | --- | --- | --- | --- |
    | byte | num = obj.byteValue(); | long | num = obj.longValue(); |
    | char | ch = obj.charValue(); | float | num = obj.floatValue(); |
    | short | num = obj.shortValue(); | double | num = obj.doubleValue(); |
    | int | num = obj.intValue(); | boolean | bool = obj.booleanValue(); |
    
    ```java
    // 박싱과 언박싱
    public class BoxingUnBoxingExample {
        public static void main(String[] args) {
            // ★ 박싱: 기본 타입 값·문자열로 Integer 객체를 만듦
            Integer obj1 = new Integer(100);
            Integer obj2 = new Integer("200");
            Integer obj3 = Integer.valueOf("300");
    
            // ★ 언박싱: xxxValue()로 기본 타입 값을 꺼내 100 + 200 + 300 = 600
            int sum = obj1.intValue() + obj2.intValue() + obj3.intValue();
    
            System.out.println(sum);
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    600
    ```
    
    ---
    
    ```java
    // Wrapper 클래스의 문자열 파라미터를 받는 생성자 사용 예
    class WrapperExample2 {
        public static void main(String[] args) {
            int total = 0;
            for (int cnt = 0; cnt < args.length; cnt++) {
                Integer obj = new Integer(args[cnt]); // ★ 문자열 "10", "20", "30"으로 Integer 객체 생성
                total += obj.intValue();
            }
            System.out.println(total);
        }
    }
    ```
    
    ↳ 실행 결과 (java WrapperExample2 10 20 30 실행 시)
    
    ```text
    60
    ```
    

### Wrapper 클래스의 정적 메서드와 상수

- 프리미티브 타입의 비트 패턴을 문자열로 리턴하는 메서드
    
    ```java
    String str1 = Integer.toBinaryString(9); // "1001"을 리턴
    // "101111101011110000100000000"을 리턴
    String str2 = Long.toBinaryString(100000000L);
    ```
    
- 부동소수점수와 똑같은 비트 패턴을 갖는 정수를 리턴하는 메서드
    
    ```java
    // 1.5f와 똑같은 비트 패턴의 int 값을 리턴
    int num1 = Float.floatToRawIntBits(1.5f);
    // 1.0005와 똑같은 비트 패턴의 long 값을 리턴
    long num2 = Double.doubleToRawLongBits(1.0005);
    ```
    
- 문자열을 프리미티브 타입으로 바꾸는 메서드
    
    ![](5-5-Wrapper-%ED%81%B4%EB%9E%98%EC%8A%A4/c2d3c6b7-d6c3-472a-a2ce-ae5b9aa2b00a.png)
    
    | 타입 | 문자열을 기본 타입으로 변환 | 타입 | 문자열을 기본 타입으로 변환 |
    | --- | --- | --- | --- |
    | byte | num = Byte.parseByte("10"); | float | num = Float.parseFloat("2.5F"); |
    | short | num = Short.parseShort("100"); | double | num = Double.parseDouble("3.5"); |
    | int | num = Integer.parseInt("1000"); | boolean | bool = Boolean.parseBoolean("true"); |
    | long | num = Long.parseLong("10000"); |  |  |
    
    ```java
    public class StringToPrimitiveValueExample {
        public static void main(String[] args) {
            int value1 = Integer.parseInt("10"); // ★ 문자열 "10" → int 10
            double value2 = Double.parseDouble("3.14"); // ★ 문자열 "3.14" → double 3.14
            boolean value3 = Boolean.parseBoolean("true");
    
            System.out.println("value1: " + value1);
            System.out.println("value2: " + value2);
            System.out.println("value3: " + value3);
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    value1: 10
    value2: 3.14
    value3: true
    ```
    
- Wrapper 클래스의 생성자를 대신하는 메서드
    
    ![](5-5-Wrapper-%ED%81%B4%EB%9E%98%EC%8A%A4/42eb233c-2251-483c-bfca-8ee2b3597da2.png)
    
- Wrapper 클래스에 선언되어 있는 상수들
    
    | 상수 | 의미 | 예 (실제 값) |
    | --- | --- | --- |
    | MIN_VALUE | 그 타입이 저장할 수 있는 가장 작은 값 | Byte.MIN_VALUE → -128, Integer.MIN_VALUE → -2147483648 |
    | MAX_VALUE | 그 타입이 저장할 수 있는 가장 큰 값 | Byte.MAX_VALUE → 127, Integer.MAX_VALUE → 2147483647 |
    | SIZE | 값을 저장하는 데 쓰는 비트 수 | Integer.SIZE → 32 |
    | BYTES | 값을 저장하는 데 쓰는 바이트 수 | Integer.BYTES → 4 |
    | POSITIVE_INFINITY, NEGATIVE_INFINITY | 양의 무한대, 음의 무한대 (Float, Double) | 1.0 / 0 → Infinity |
    | NaN | 숫자가 아님(Not a Number) (Float, Double) | 0.0 / 0 → NaN |
    | TRUE, FALSE | true, false 값을 가진 Boolean 객체 | Boolean.TRUE |
    
    > Float.MIN_VALUE, Double.MIN_VALUE는 음수 최솟값이 아니라 0보다 큰 가장 작은 양수다(Double.MIN_VALUE → 4.9E-324).
    
    ```java
    // Wrapper 클래스의 상수 사용 예
    class WrapperConstantExample {
        public static void main(String[] args) {
            System.out.println("byte 범위: " + Byte.MIN_VALUE + " ~ " + Byte.MAX_VALUE); // ★ -128 ~ 127
            System.out.println("int 범위: " + Integer.MIN_VALUE + " ~ " + Integer.MAX_VALUE);
            System.out.println("long 최댓값: " + Long.MAX_VALUE);
            System.out.println("int 크기: " + Integer.SIZE + "비트, " + Integer.BYTES + "바이트"); // ★ 32비트 = 4바이트
            System.out.println("char 범위: " + (int) Character.MIN_VALUE + " ~ " + (int) Character.MAX_VALUE);
            System.out.println("double의 가장 작은 양수: " + Double.MIN_VALUE); // ★ 4.9E-324: 음수 최솟값이 아님
            System.out.println("1.0 / 0: " + (1.0 / 0)); // ★ 결과는 Double.POSITIVE_INFINITY
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    byte 범위: -128 ~ 127
    int 범위: -2147483648 ~ 2147483647
    long 최댓값: 9223372036854775807
    int 크기: 32비트, 4바이트
    char 범위: 0 ~ 65535
    double의 가장 작은 양수: 4.9E-324
    1.0 / 0: Infinity
    ```
    

### 자동 Boxing과 자동 Unboxing

- 자동 Boxing : 래퍼 객체를 써야할 자리에 프리미티브 값을 썼을 때 일어나는 래퍼 객체로의 자동 변환
- 자동 Unboxing : 프리미티브 값을 써야할 자리에 래퍼 객체를 썼을 때 일어나는 프리미티브 값으로의 자동 변환

```java
// 자동 Unboxing이 일어나는 경우
class WrapperExample4 {
    public static void main(String[] args) {
        Integer obj = new Integer("10");
        int sum = obj + 20; // ★ 연산 시 자동 Unboxing: 10 + 20 = 30
        int value = obj; // ★ 대입 시 자동 Unboxing: Integer 객체 → int 10
        System.out.println(value);
        System.out.println(sum);
    }
}
```

↳ 실행 결과

```text
10
30
```

---

```java
// 자동 Boxing이 일어나는 경우
class WrapperExample5 {
    public static void main(String[] args) {
        printDouble(new Double(123.45));
        printDouble(123.45); // ★ double 값 123.45가 Double 객체로 자동 Boxing되어 전달
    }

    static void printDouble(Double obj) {
        System.out.println(obj);
    }
}
```

↳ 실행 결과

```text
123.45
123.45
```

### 포장값 비교

```java
public class ValueCompareExample {
    public static void main(String[] args) {
        System.out.println("[-128~127 초과값일 경우]");
        Integer obj1 = 300;
        Integer obj2 = 300;
        System.out.println("==결과: " + (obj1 == obj2)); // ★ 서로 다른 객체의 주소 비교라 false
        System.out.println("언박싱후 ==결과: " + (obj1.intValue() == obj2.intValue()));
        System.out.println("equals() 결과: " + obj1.equals(obj2)); // ★ 값 비교는 equals()로 → true
        System.out.println();

        System.out.println("[-128~127 범위값일 경우]");
        Integer obj3 = 10;
        Integer obj4 = 10;
        System.out.println("==결과: " + (obj3 == obj4)); // ★ -128~127은 같은 객체를 재사용해 true

        System.out.println("언박싱후 ==결과: " + (obj3.intValue() == obj4.intValue()));
        System.out.println("equals() 결과: " + obj3.equals(obj4));
    }
}
```

↳ 실행 결과

```text
[-128~127 초과값일 경우]
==결과: false
언박싱후 ==결과: true
equals() 결과: true

[-128~127 범위값일 경우]
==결과: true
언박싱후 ==결과: true
equals() 결과: true
```