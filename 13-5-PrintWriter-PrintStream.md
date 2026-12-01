# 13-5. PrintWriter/PrintStream

데이터를 포맷해서 파일로 출력하는 클래스

## PrintWriter

### 사용 방법

- PrintWriter 객체를 생성
    
    ![](13-5-PrintWriter-PrintStream/a2c40c0f-d63b-4838-b1a3-59ce26c8af07.png)
    
- print, println, printf 메서드 호출
    
    ```java
    writer.print(12); // "12"라는 문자열을 출력
    writer.print(10000L); // "10000"이라는 문자열을 출력
    
    writer.println(1.5); // "1.5"라는 문자열과 줄바꿈 문자를 출력
    writer.println(true); // "true"라는 문자열과 줄바꿈 문자를 출력
    
    writer.printf("%d년 %d월 %d일", 2006, 4, 19); // "2006년 4월 19일"이라는 문자열을 출력
    writer.printf("파이=%4.2f", Math.PI); // "파이=3.14"라는 문자열을 출력
    ```
    
- 아규먼트 인덱스(argument index)
    
    ```java
    writer.printf("%1$tY년 %1$tm월 %1$td일", new GregorianCalendar()); // 날짜를 "YYYY년 MM월 DD일" 포맷으로 출력
    writer.printf("%1$d는 16진수로 %1$x.", 100); // "100은 16진수로 64."라는 문자열을 출력
    writer.printf("%2$d년 %3$d월 %1$d일", 1, 1919, 3); // "1919년 3월 1일"이라는 문자열을 출력
    ```
    

```java
import java.io.*;
import java.util.*;

class PrintWriterExample1 {
    public static void main(String[] args) {
        PrintWriter writer = null;
        try {
            writer = new PrintWriter("output.txt"); // ★ 파일 이름으로 바로 PrintWriter 생성
            // 비교: 이렇게 BufferedWriter를 연결해서 생성해도 결과는 같음
            //writer = new PrintWriter(new BufferedWriter(new FileWriter("output.txt")));
            writer.println("     *** 성적표 ***     ");
            // ★ 형식을 지정해 파일에 출력 → 김지영 : 92 87 95 91.3
            writer.printf("%3s :%3d%3d%3d%5.1f%n", "김지영", 92, 87, 95, 91.3f);
            writer.printf("%3s :%3d%3d%3d%5.1f%n", "박현식", 100, 90, 88, 92.7f);
            writer.printf("%3s :%3d%3d%3d%5.1f%n", "최민재", 75, 88, 85, 82.7f);
            writer.printf("작성일자 :%1$tY년%1$tm월%1$td일", new GregorianCalendar());
            System.out.println("파일에 기록되었습니다.");
        } catch (IOException ioe) {
            System.out.print("파일로 출력할 수 없습니다.");
        } finally {
            try { writer.close(); } catch (Exception e) {}
        }
    }
}
```

↳ 실행 결과

```text
파일에 기록되었습니다.
```

↳ 실행 결과 (output.txt에 저장된 내용)

```text
     *** 성적표 ***
김지영 : 92 87 95 91.3
박현식 :100 90 88 92.7
최민재 : 75 88 85 82.7
작성일자 :2026년11월30일
```

> 작성일자는 실행한 날짜로 출력됨

## PrintStream 클래스

System.out.println, System.out.print, System.out.printf 메서드가 속하는 클래스

```java
import java.io.FileOutputStream;
import java.io.PrintStream;

public class PrintStreamExample {
    public static void main(String[] args) throws Exception {
        FileOutputStream fos = new FileOutputStream("print.txt");
        PrintStream ps = new PrintStream(fos); // ★ 바이트 출력 스트림에 PrintStream 연결

        ps.println("[프린터 보조 스트림]");
        ps.print("마치 "); // ★ print()는 줄바꿈 없이 출력
        ps.println("프린터가 출력하는 것처럼 ");
        ps.println("데이터를 출력합니다.");

        ps.flush(); ps.close(); fos.close();
    }
}
```

↳ 실행 결과 (print.txt에 저장된 내용)

```text
[프린터 보조 스트림]
마치 프린터가 출력하는 것처럼
데이터를 출력합니다.
```

- printf() 메서드
    
    
    | 형식화된 문자 |  | 설명 | 출력 형태 |
    | --- | --- | --- | --- |
    | 정수 | %d | 정수 | 123 |
    |  | %6d | 6자리 정수. 왼쪽 빈자리 공백 | ___123 |
    |  | %-6d | 6자리 정수. 오른쪽 빈자리 공백 | 123___ |
    |  | %06d | 6자리 정수. 왼쪽 빈자리 0 채움 | 000123 |
    | 실수 | %10.2f | 소수점 이상 7자리, 소수점 이하 2자리. 왼쪽 빈자리 공백 | ____123.45 |
    |  | %-10.2f | 소수점 이상 7자리, 소수점 이하 2자리. 오른쪽 빈자리 공백 | 123.45____ |
    |  | %010.2f | 소수점 이상 7자리, 소수점 이하 2자리. 왼쪽 빈자리 0 채움 | 0000123.45 |
    | 문자열 | %s | 문자열 | abc |
    |  | %6s | 6자리 문자열. 왼쪽 빈자리 공백 | ___abc |
    |  | %-6s | 6자리 문자열. 오른쪽 빈자리 공백 | abc___ |
    | 날짜 | %tY | 4자리 년 | 2010 |
    |  | %ty | 2자리 년 | 10 |
    |  | %tm | 2자리 월 | 01 |
    |  | %td | 2자리 일 | 06 |
    |  | %tH | 2자리 시(0~23) | 08 |
    |  | %tI | 2자리 시(01~12) | 08 |
    |  | %tM | 2자리 분 | 06 |
    |  | %tS | 2자리 초 | 24 |
    | 특수문자 | \t | 탭(tab) |  |
    |  | \n | 줄바꿈 |  |
    |  | %% | % | % |

```java
import java.util.Date;
public class PrintfExample {
    public static void main(String[] args) {
        System.out.printf("상품의 가격:%d원\n", 123);
        System.out.printf("상품의 가격:%6d원\n", 123); // ★ 6자리, 왼쪽 빈자리 공백 →    123
        System.out.printf("상품의 가격:%-6d원\n", 123);
        System.out.printf("상품의 가격:%06d원\n", 123);

        System.out.printf("반지름이%d인 원의 넓이:%10.2f\n", 10, Math.PI * 10 * 10);

        System.out.printf("%6d |%-10s |%10s\n", 1, "홍길동", "도적");

        Date now = new Date();
        System.out.printf("오늘은%tY년%tm월%td일 입니다\n", now, now, now);
        // ★ 1$: 첫 번째 매개값을 반복해서 사용
        System.out.printf("오늘은%1$tY년%1$tm월%1$td일 입니다\n", now);
        System.out.printf("현재%1$tH시%1$tM분%1$tS초 입니다\n", now);
    }
}
```

↳ 실행 결과

```text
상품의 가격:123원
상품의 가격:   123원
상품의 가격:123   원
상품의 가격:000123원
반지름이10인 원의 넓이:    314.16
     1 |홍길동        |        도적
오늘은2026년11월30일 입니다
오늘은2026년11월30일 입니다
현재23시08분54초 입니다
```

> 날짜와 시간은 실행할 때마다 달라짐

---

```java
import java.util.*;
class PrintStreamExample1 {
    public static void main(String[] args) {
        System.out.println("     *** 성적표 ***     ");
        // ★ System.out도 PrintStream 객체라 printf() 사용
        System.out.printf("%3s :%3d%3d%3d%5.1f%n", "김지영", 92, 87, 95, 91.3f);
        System.out.printf("%3s :%3d%3d%3d%5.1f%n", "박현식", 100, 90, 88, 92.7f);
        System.out.printf("%3s :%3d%3d%3d%5.1f%n", "최민재", 75, 88, 85, 82.7f);
        System.out.printf("작성일자 :%1$tY년%1$tm월%1$td일", new GregorianCalendar());
    }
}
```

↳ 실행 결과

```text
     *** 성적표 ***
김지영 : 92 87 95 91.3
박현식 :100 90 88 92.7
최민재 : 75 88 85 82.7
작성일자 :2026년11월30일
```

> 작성일자는 실행한 날짜로 출력됨