# 11-1. List 컬렉션

| 기능 | 메서드 | 설명 |
| --- | --- | --- |
| 객체 추가 | boolean add(E e) | 주어진 객체를 맨 끝에 추가 |
|  | void add(int index, E element) | 주어진 인덱스에 객체 추가 |
|  | E set(int index, E element) | 주어진 인덱스에 저장된 객체를 주어진 객체로 바꿈 |
| 객체 검색 | boolean contains(Object o) | 주어진 객체가 저장되어 있는지 여부 |
|  | E get(int index) | 주어진 인덱스에 저장된 객체를 리턴 |
|  | boolean isEmpty() | 컬렉션이 비어 있는지 조사 |
|  | int size() | 저장되어 있는 전체 객체 수를 리턴 |
| 객체 삭제 | void clear() | 저장된 모든 객체를 삭제 |
|  | E remove(int index) | 주어진 인덱스에 저장된 객체를 삭제 |
|  | boolean remove(Object o) | 주어진 객체를 삭제 |

## ArrayList

내부 배열에 객체를 저장해서 인덱스로 관리, 가변길이로 사용 가능

### 기본적인 사용 방법

- ArrayList 객체 생성
    - 먼저 리스트에 저장할 데이터의 타입을 정한다.
    - 그 타입을 타입 파라미터(참조 타입만 가능)로 삼아서 ArrayList 객체를 생성한다.
    - 내부 배열의 기본 용량은 10이며, 공간이 모자라면 자동으로 늘어남
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/61920ccd-aaec-463b-b67b-6db54cd5cd2a.png)
    
- 데이터 추가
    - 차례대로 추가 : add(데이터)로 맨 끝에 차례대로 저장, 타입 파라미터와 맞는 데이터만 넣을 수 있음
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/bcbd1c1b-150f-4ff0-aed9-1fc62dbcc525.png)
        
    - 데이터 중간에 삽입 : add(인덱스, 데이터)로 그 위치에 넣고, 뒤의 데이터는 한 칸씩 밀림
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/bb5155b7-e8c6-4c40-bccd-f0605cfc100e.png)
        
- 데이터 가져오기
    - 데이터 가져오기 : get(인덱스)로 그 위치의 데이터를 리턴
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/00c70cc2-076b-43a3-a41c-8edd385df852.png)
        
    - 데이터의 수 가져오기 : size()로 저장된 데이터의 수를 리턴
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/7c92e535-6823-4e7f-a417-c97814e10ecf.png)
        
- 데이터 교체/삭제
    - 기존 데이터 교체 : set(인덱스, 데이터)로 그 위치의 데이터를 바꿈
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/db842851-c252-4924-b51d-029248ee88bb.png)
        
    - 데이터 삭제 : remove(인덱스) 또는 remove(데이터)로 삭제, 뒤의 데이터는 한 칸씩 앞으로 당겨짐
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/bf062962-c35b-45fc-94d8-e8e3c985160f.png)
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/ef4e37a0-0955-421e-aaea-d25fff02cb75.png)
        
- 데이터 검색
    - 데이터 검색 : indexOf(데이터)로 처음 찾은 위치를 리턴(없으면 -1)
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/e9b8aff3-0436-47b5-a43d-980135cf7c94.png)
        
    - 데이터를 뒤에서부터 검색 : lastIndexOf(데이터)로 마지막으로 찾은 위치를 리턴
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/db01a8a6-b557-42f1-bb08-324da7f68e10.png)
        

```java
// ArrayList 클래스의 사용 예
import java.util.*;

class ArrayListExample1 {
    public static void main(String[] args) {
        ArrayList<String> list = new ArrayList<String>(); // ★ String 객체만 저장하는 리스트 생성
        list.add("포도");
        list.add("딸기");
        list.add("복숭아");
        int num = list.size(); // ★ 저장된 데이터의 수: 3
        for (int cnt = 0; cnt < num; cnt++) {
            String str = list.get(cnt); // ★ 인덱스(0부터)로 데이터 가져오기
            System.out.println(str);
        }
    }
}
```

↳ 실행 결과

```text
포도
딸기
복숭아
```

---

```java
// ArrayList에 데이터를 삽입/수정/삭제하는 예
import java.util.*;

class ArrayListExample2 {
    public static void main(String[] args) {
        ArrayList<String> list = new ArrayList<String>();
        list.add("포도");
        list.add("딸기");
        list.add("복숭아");
        list.add(2, "키위"); // ★ 인덱스 2에 삽입 → 포도, 딸기, 키위, 복숭아
        list.set(0, "오렌지"); // ★ 인덱스 0을 교체 → 오렌지, 딸기, 키위, 복숭아
        list.remove(1); // ★ 인덱스 1을 삭제 → 오렌지, 키위, 복숭아
        list.remove("키위");
        int num = list.size();
        for (int cnt = 0; cnt < num; cnt++) {
            String str = list.get(cnt);
            System.out.println(str);
        }
    }
}
```

↳ 실행 결과

```text
오렌지
복숭아
```

---

```java
// ArrayList의 데이터를 검색하는 예
import java.util.*;

class ArrayListExample3 {
    public static void main(String[] args) {
        ArrayList<String> list = new ArrayList<String>();
        list.add("머루");
        list.add("사과");
        list.add("앵두");
        list.add("자두");
        list.add("사과");
        int index1 = list.indexOf("사과"); // ★ 앞에서부터 검색 → 1
        int index2 = list.lastIndexOf("사과"); // ★ 뒤에서부터 검색 → 4
        System.out.println("첫번째 사과: " + index1);
        System.out.println("마지막 사과: " + index2);
    }
}
```

↳ 실행 결과

```text
첫번째 사과: 1
마지막 사과: 4
```

---

```java
import java.util.Arrays;
import java.util.List;

public class ArraysAsListExample {
    public static void main(String[] args) {
        List<String> list1 = Arrays.asList("홍길동", "신용권", "감자바"); // ★ 나열한 값으로 List 생성
        for (String name : list1) {
            System.out.println(name);
        }

        List<Integer> list2 = Arrays.asList(1, 2, 3);
        for (int value : list2) { // ★ Integer 요소를 int 변수로 받음(자동 언박싱)
            System.out.println(value);
        }
    }
}
```

↳ 실행 결과

```text
홍길동
신용권
감자바
1
2
3
```

---

```java
import java.util.ArrayList;
import java.util.Scanner;

public class ArrayListSearchExample {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        ArrayList<String> al = new ArrayList<String>();

        al.add("aaa");
        al.add("bbb");
        al.add(1, "ccc");
        al.add(2, "fff");
        for (int i = 0; i < al.size(); i++) {
            System.out.println(i + "번째 요소 : " + al.get(i));
        }

        System.out.println("검색할 값을 입력하라");
        String srh = sc.next();
        int idx = 0;
        if (al.contains(srh)) { // ★ 리스트에 값이 있으면 true
            idx = al.indexOf(srh);
            System.out.println(idx + "위치에서 " + al.get(idx) + " 검색");
        } else {
            System.out.println("찾는 값이 없다.");
        }

        System.out.println("삭제할 값을 입력하라");
        srh = sc.next();
        idx = 0;
        if (al.contains(srh)) {
            idx = al.indexOf(srh);
            al.remove(idx);
        } else {
            System.out.println("해당 값이 없다.");
        }
        for (int i = 0; i < al.size(); i++) {
            System.out.println(i + "번째 요소 : " + al.get(i));
        }

        System.out.println("전체 삭제");
        al.clear();

        if (al.isEmpty()) { // ★ 저장된 요소가 하나도 없으면 true
            System.out.println("리스트가 비었다.");
        } else {
            for (int i = 0; i < al.size(); i++) {
                System.out.println(i + "번째 요소 : " + al.get(i));
            }
        }
    }
}
```

↳ 실행 결과

```text
0번째 요소 : aaa
1번째 요소 : ccc
2번째 요소 : fff
3번째 요소 : bbb
검색할 값을 입력하라
fff⏎
2위치에서 fff 검색
삭제할 값을 입력하라
ccc⏎
0번째 요소 : aaa
1번째 요소 : fff
2번째 요소 : bbb
전체 삭제
리스트가 비었다.
```

## LinkedList

인접 참조를 링크해서 체인처럼 관리

### 기본적인 사용 방법

ArrayList 클래스와 동일

- LinkedList 객체 생성 : ArrayList와 달리 생성할 때 데이터 저장 공간(배열)을 미리 만들지 않음
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/201b930a-c784-474d-9d25-1c5a950999e3.png)
    
- 데이터 추가 : add(데이터)를 호출할 때마다 마지막 데이터와 서로 가리키는 링크로 연결되어 저장됨
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/142c24cc-efbc-4fc1-a4e4-7de7f14462d8.png)
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/0c80fe15-53a8-40dd-9527-9f1ca003ed93.png)
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/5fb6723e-3291-4624-a44c-0f1007ec9766.png)
    
- 데이터를 중간에 삽입 : 넣을 위치의 링크를 끊고 새 데이터와 링크를 다시 연결함(뒤의 데이터를 옮기지 않음)
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/a5f1ca7b-8ae0-49ee-9ad5-5341e56c01d9.png)
    
- 데이터 가져오기 : get(인덱스)는 첫 데이터부터 링크를 따라가며 찾으므로, 데이터를 차례로 읽을 때는 아래 「Iterator」가 더 효율적임
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/0f1b4bc3-9c51-48b6-b29d-a6ad5c6c0349.png)
    
- 데이터 삭제 : 삭제할 데이터 양쪽의 링크를 끊고 앞뒤 데이터를 직접 연결함
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/a5e25dd7-47a5-4953-8fb8-1b27a464ec6d.png)
    

```java
// LinkedList의 사용 예
import java.util.*;

class LinkedListExample1 {
    public static void main(String[] args) {
        LinkedList<String> list = new LinkedList<String>(); // ★ 사용 방법은 ArrayList와 같음
        list.add("포도");
        list.add("딸기");
        list.add("복숭아");
        int num = list.size();
        for (int cnt = 0; cnt < num; cnt++) {
            String str = list.get(cnt);
            System.out.println(str);
        }
    }
}
```

↳ 실행 결과

```text
포도
딸기
복숭아
```

---

```java
// LinkedList에 데이터를 삽입/수정/삭제하는 예
import java.util.*;

class LinkedListExample2 {
    public static void main(String[] args) {
        LinkedList<String> list = new LinkedList<String>();
        list.add("포도");
        list.add("딸기");
        list.add("복숭아");
        list.add(2, "키위"); // ★ 중간 삽입: 앞뒤 링크만 바꾸므로 데이터 이동이 없음
        list.set(0, "오렌지");
        list.remove(1);
        list.remove("키위");
        int num = list.size();
        for (int cnt = 0; cnt < num; cnt++) {
            String str = list.get(cnt);
            System.out.println(str);
        }
    }
}
```

↳ 실행 결과

```text
오렌지
복숭아
```

---

```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;

public class LinkedListExample {
    public static void main(String[] args) {
        List<String> list1 = new ArrayList<String>();
        List<String> list2 = new LinkedList<String>();

        long startTime;
        long endTime;

        startTime = System.nanoTime();
        for (int i = 0; i < 10000; i++) {
            list1.add(0, String.valueOf(i)); // ★ ArrayList: 맨 앞 삽입마다 기존 데이터를 한 칸씩 뒤로 이동
        }

        endTime = System.nanoTime();
        System.out.println("ArrayList 걸린시간: " + (endTime - startTime) + " ns");

        startTime = System.nanoTime();
        for (int i = 0; i < 10000; i++) {
            list2.add(0, String.valueOf(i)); // ★ LinkedList: 링크만 연결하므로 더 빠름
        }
        endTime = System.nanoTime();
        System.out.println("LinkedList 걸린시간: " + (endTime - startTime) + " ns");
    }
}
```

↳ 실행 결과

```text
ArrayList 걸린시간: 5292700 ns
LinkedList 걸린시간: 1556000 ns
```

> 실행할 때마다 값이 달라질 수 있음

### 스택, 큐

- 스택 : 데이터를 넣은 순서의 역순으로만 꺼낼 수 있는 자료 구조
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/578c5517-7e79-45c0-8021-99fc20c23fe4.png)
    
    1. 스택 생성 : LinkedList 객체를 만들어 스택으로 사용
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/2d0bba65-9197-4e71-9fd4-85d0337b690d.png)
        
    2. 데이터 넣기 : addLast(데이터)로 스택의 맨 위(마지막)에 차례대로 넣음
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/ec5b0bee-b192-4a31-a6d2-14dc3514d9a1.png)
        
    3. 데이터를 삭제하지 않고 꺼내기 : getLast()로 맨 위 데이터를 리턴(삭제하면서 꺼낼 때는 removeLast())
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/3441f46d-feb3-4e37-a96e-745159ebecf5.png)
        
    
    ```java
    // LinkedList 클래스를 스택으로 사용하는 예
    import java.util.*;
    
    class StackExample1 {
        public static void main(String[] args) {
            LinkedList<Integer> stack = new LinkedList<Integer>();
            stack.addLast(12); // ★ 데이터를 맨 뒤(스택의 꼭대기)에 넣기
            stack.addLast(59);
            stack.addLast(7);
            // push로 넣었으면 pop으로, addLast로 넣었으면 removeLast로 꺼낸다. (push()·pop()도 LinkedList의 스택용 메서드)
            while (!stack.isEmpty()) {
                Integer num = stack.removeLast(); // ★ 마지막에 넣은 데이터부터 꺼냄 → 7, 59, 12
                System.out.println(num);
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    7
    59
    12
    ```
    
- 큐 : 데이터를 넣은 순서와 같은 순서로만 꺼낼 수 있는 자료구조
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/6351c704-91ad-405a-9089-dbcd5bb15a71.png)
    
    1. 큐 생성 : LinkedList 객체를 만들어 큐로 사용
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/b177ab93-5548-4bed-be7b-c9c23d2d7bd2.png)
        
    2. 데이터 넣기 : offer(데이터)로 큐의 맨 뒤에 넣음
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/ae483330-0699-4678-9fc2-b6082f00adba.png)
        
    3. 데이터 꺼내기 : poll()은 맨 앞 데이터를 꺼내면서 삭제하고, peek()은 삭제하지 않고 리턴만 함
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/99126c08-5175-48a4-963a-a62eff133eff.png)
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/54074cba-11bc-41cd-b910-bc5333242dac.png)
        
    
    ```java
    // LinkedList 클래스를 큐로 사용하는 예
    import java.util.*;
    
    class QueueExample1 {
        public static void main(String[] args) {
            LinkedList<String> queue = new LinkedList<String>();
            queue.offer("토끼"); // ★ 데이터를 큐의 맨 뒤에 넣기
            queue.offer("사슴");
            queue.offer("호랑이");
            while (!queue.isEmpty()) {
                String str = queue.poll(); // ★ 먼저 넣은 데이터부터 꺼냄 → 토끼, 사슴, 호랑이
                System.out.println(str);
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    토끼
    사슴
    호랑이
    ```

## Iterator

컬렉션에 저장된 데이터를 탐색, 효율적인 데이터 순차 접근

- 사용 방법
    1. iterator() 메서드를 호출해 Iterator 객체를 얻음
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/95b9b7cf-75d9-435d-af1f-7fcf8d21c45e.png)
        
    2. Iterator 객체의 next() 메서드로 데이터를 하나씩 읽음, 더 읽을 데이터가 없으면 NoSuchElementException 발생
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/f98ad96b-79e4-4f4c-a0c8-acaa5e933885.png)
        
    3. NoSuchElementException의 발생을 막는 방법 : hasNext()가 true인 동안만 next()를 호출
        
        ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/8b0ce79e-0419-4fdb-910f-48f70adceed9.png)
        
    
    ```java
    // Iterator의 사용 예
    import java.util.*;
    
    class LinkedListExample3 {
        public static void main(String[] args) {
            LinkedList<String> list = new LinkedList<String>();
            list.add("망고");
            list.add("파인애플");
            list.add("바나나");
            Iterator<String> iterator = list.iterator(); // ★ 리스트에서 Iterator 객체 얻기
            while (iterator.hasNext()) { // ★ 남은 데이터가 있을 때만 next() 호출 → 예외 방지
                String str = iterator.next();
                System.out.println(str);
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    망고
    파인애플
    바나나
    ```
    
- 향상된 for문으로 리스트를 사용하는 방법
    
    ![](11-1-List-%EC%BB%AC%EB%A0%89%EC%85%98/a28378f2-d75e-45e7-9e04-f587a7f0af51.png)
    
    이런 형식의 for 문에서는 리스트로부터 Iterator 객체가 자동으로 얻어지고,
    그 Iterator 객체를 이용하여 얻은 데이터가 str 변수에 자동으로 대입됩니다.

## 연습문제

성적 처리 시리즈 ④ — 이전과 달라진 점: 배열 대신 ArrayList에 Sungjuk을 저장하고(SungjukEx05), 메뉴로 입력·출력·조회·수정·삭제한다(SungjukEx06).

```java
// 파일: Sungjuk.java
import java.util.Scanner;

public class Sungjuk {
    String hakbun, irum;
    int kor, eng, math;
    int tot;
    double avg;
    String grade;
    static Scanner in = new Scanner(System.in);
    int cnt = 0;

    public boolean input() {
        System.out.print("학번 입력 => ");
        hakbun = in.next();
        if (hakbun.toUpperCase().equals("EXIT")) {
            return true;
        }
        System.out.print("이름 입력 => ");
        irum = in.next();
        System.out.print("국어 입력 => ");
        kor = in.nextInt();
        System.out.print("영어 입력 => ");
        eng = in.nextInt();
        System.out.print("수학 입력 => ");
        math = in.nextInt();
        return false;
    }

    public void process() {
        tot = kor + eng + math;
        avg = tot / 3.0;

        switch ((int) (avg / 10)) {
            case 10:
            case 9:
                grade = "A";
                break;
            case 8:
                grade = "B";
                break;
            case 7:
                grade = "C";
                break;
            case 6:
                grade = "D";
                break;
            default:
                grade = "F";
                break;
        }
    }

    public void output() {
        System.out.printf("%s\t%s\t%d\t%d\t%d\t%d\t%.2f\t%s\n",
                hakbun, irum, kor, eng, math, tot, avg, grade);
    }
}
```

```java
// 파일: SungjukEx05.java
import java.util.ArrayList;

public class SungjukEx05 {
    public static void main(String[] args) {
        ArrayList<Sungjuk> list = new ArrayList<Sungjuk>(); // ★ Sungjuk 객체를 저장하는 리스트
        Sungjuk obj = null;

        while (true) {
            obj = new Sungjuk();
            if (obj.input()) {
                break;
            }
            obj.process();
            list.add(obj); // ★ 입력한 개수만큼 리스트가 늘어남(배열처럼 크기를 정하지 않음)
            System.out.println();
        }
        System.out.println("\n                 ***성적표***");
        System.out.printf("학번\t\t이름\t국어\t영어\t수학\t총점\t평균\t등급\n");
        System.out.printf("================================================================\n");
        printSungjuk(list);
        System.out.printf("================================================================\n");
    }

    public static void printSungjuk(ArrayList<Sungjuk> list) {
        Sungjuk obj = null;
        for (int i = 0; i < list.size(); i++) {
            obj = list.get(i);
            obj.output();
        }
    }
}
```

↳ 실행 결과

```text
학번 입력 => 2001⏎
이름 입력 => 홍길동⏎
국어 입력 => 90⏎
영어 입력 => 85⏎
수학 입력 => 77⏎

학번 입력 => 2002⏎
이름 입력 => 이순신⏎
국어 입력 => 80⏎
영어 입력 => 70⏎
수학 입력 => 60⏎

학번 입력 => EXIT⏎

                 ***성적표***
학번        이름    국어    영어    수학    총점    평균    등급
================================================================
2001    홍길동    90    85    77    252    84.00    B
2002    이순신    80    70    60    210    70.00    C
================================================================
```

---

```java
import java.util.ArrayList;
import java.util.Scanner;

public class SungjukEx06 {
    static Scanner in = new Scanner(System.in);

    public static void main(String[] args) {
        ArrayList<Sungjuk> list = new ArrayList<Sungjuk>();
        int menu;
        do {
            printMenu();
            System.out.print("메뉴 선택 => ");
            menu = in.nextInt();
            if (menu == 6) {
                System.out.println("\n프로그램 종료...");
                break;
            }
            switch (menu) {
                case 1:
                    System.out.println();
                    inputSungjuk(list);
                    break;
                case 2:
                    printSungjuk(list);
                    break;
                case 3:
                    searchSungjuk(list);
                    break;
                case 4:
                    updateSungjuk(list);
                    break;
                case 5:
                    deleteSungjuk(list);
                    break;
                default:
                    break;
            }
        } while (true);
    }

    static void printMenu() {
        System.out.println("** 메뉴 **");
        System.out.println("1. 성적 입력");
        System.out.println("2. 성적 출력");
        System.out.println("3. 성적 조회");
        System.out.println("4. 성적 수정");
        System.out.println("5. 성적 삭제");
        System.out.println("6. 종       료");
        System.out.println();
    }

    static void inputSungjuk(ArrayList<Sungjuk> list) {
        Sungjuk obj = new Sungjuk();
        obj.input();
        for (int i = 0; i < list.size(); i++) {
            if (list.get(i).hakbun.equals(obj.hakbun)) { // ★ 리스트를 차례로 보며 같은 학번이 있는지 검사
                System.out.println("\n이미 존재하는 학번입니다!!!\n\n");
                return;
            }
        }
        obj.process();
        list.add(obj);
        System.out.printf("\n%s 학번 성적 입력 성공!!!\n\n", obj.hakbun);
    }

    static void printSungjuk(ArrayList<Sungjuk> list) {
        Sungjuk obj = null;

        System.out.println("\n             *** 성적표 ***");
        System.out.println("======================================");
        System.out.println(" 학번       이름       국어       영어       수학       총점       평균       등급");
        System.out.println("======================================");
        for (int i = 0; i < list.size(); i++) {
            obj = list.get(i);
            obj.output();
        }
        System.out.println("======================================\n");
    }

    static void searchSungjuk(ArrayList<Sungjuk> list) {
        Sungjuk obj = null;
        System.out.print("\n조회할 학번 입력  => ");
        String hakbun = in.next();

        for (int i = 0; i < list.size(); i++) {
            obj = list.get(i);
            if (obj.hakbun.equals(hakbun)) {
                System.out.println("\n======================================");
                System.out.println(" 학번       이름       국어       영어       수학       총점       평균       등급");
                System.out.println("======================================");
                obj.output();
                System.out.println("======================================\n");
                return;
            }
        }
        System.out.printf("\n%s 학번 성적 조회 실패!!!\n\n", hakbun);
    }

    static void updateSungjuk(ArrayList<Sungjuk> list) {
        Sungjuk obj = null;
        System.out.print("\n수정할 학번 입력  => ");
        String hakbun = in.next();

        for (int i = 0; i < list.size(); i++) {
            obj = list.get(i);
            if (obj.hakbun.equals(hakbun)) {
                System.out.print("\n수정할 국어 점수 입력 => ");
                obj.kor = in.nextInt(); // ★ 리스트에 저장된 객체를 직접 수정(꺼내서 다시 넣지 않아도 됨)
                System.out.print("수정할 영어 점수 입력 => ");
                obj.eng = in.nextInt();
                System.out.print("수정할 수학 점수 입력 => ");
                obj.math = in.nextInt();
                obj.process();
                System.out.printf("\n%s 학번 성적 수정 성공!!!\n\n", hakbun);
                return;
            }
        }
        System.out.printf("\n%s 학번 성적 수정 실패!!!\n\n", hakbun);
    }

    static void deleteSungjuk(ArrayList<Sungjuk> list) {
        Sungjuk obj = null;
        System.out.print("\n삭제할 학번 입력  => ");
        String hakbun = in.next();

        for (int i = 0; i < list.size(); i++) {
            obj = list.get(i);
            if (obj.hakbun.equals(hakbun)) {
                list.remove(i); // ★ 인덱스 i의 객체 삭제 → 뒤의 객체들이 한 칸씩 앞으로 이동
                System.out.printf("\n%s 학번 성적 삭제 성공!!!\n\n", hakbun);
                return;
            }
        }
        System.out.printf("\n%s 학번 성적 삭제 실패!!!\n\n", hakbun);
    }
}
```

↳ 실행 결과

```text
** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 1⏎

학번 입력 => 2001⏎
이름 입력 => 홍길동⏎
국어 입력 => 90⏎
영어 입력 => 85⏎
수학 입력 => 77⏎

2001 학번 성적 입력 성공!!!

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 1⏎

학번 입력 => 2002⏎
이름 입력 => 이순신⏎
국어 입력 => 80⏎
영어 입력 => 70⏎
수학 입력 => 60⏎

2002 학번 성적 입력 성공!!!

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 3⏎

조회할 학번 입력  => 2002⏎

======================================
 학번       이름       국어       영어       수학       총점       평균       등급
======================================
2002    이순신    80    70    60    210    70.00    C
======================================

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 4⏎

수정할 학번 입력  => 2001⏎

수정할 국어 점수 입력 => 100⏎
수정할 영어 점수 입력 => 90⏎
수정할 수학 점수 입력 => 80⏎

2001 학번 성적 수정 성공!!!

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 5⏎

삭제할 학번 입력  => 2002⏎

2002 학번 성적 삭제 성공!!!

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 2⏎

             *** 성적표 ***
======================================
 학번       이름       국어       영어       수학       총점       평균       등급
======================================
2001    홍길동    100    90    80    270    90.00    A
======================================

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 6⏎

프로그램 종료...
```

---

판매 관리 — 3-2와 달라진 점: 객체 배열 대신 LinkedList에 Panmae를 저장하고, 메뉴로 입력·출력·조회·수정·삭제한다.

```java
// 파일: Panmae.java
import java.util.Scanner;

public class Panmae {
    String code, irum;
    int su, danga, price;
    static Scanner in = new Scanner(System.in);

    Panmae() {
    }

    Panmae(String code, String irum, int su, int danga) {
        this.code = code;
        this.irum = irum;
        this.su = su;
        this.danga = danga;
    }

    void input() {
        System.out.print("제품코드 입력 => ");
        code = in.next();
        System.out.print("제품명 입력 => ");
        irum = in.next();
        System.out.print("수량 입력 => ");
        su = in.nextInt();
        System.out.print("단가 입력 => ");
        danga = in.nextInt();
    }

    void process() {
        price = su * danga;
    }

    void output() {
        System.out.printf("%8s  %-6s%6d%8d%10d\n",
                code, irum, su, danga, price);
    }
}
```

```java
// 파일: PanmaeEx03.java
import java.util.LinkedList;
import java.util.Scanner;

public class PanmaeEx03 {
    static Scanner in = new Scanner(System.in);

    public static void main(String[] args) {
        LinkedList<Panmae> list = new LinkedList<Panmae>(); // ★ Panmae 객체를 저장하는 LinkedList
        int menu;

        do {
            printMenu();
            System.out.print("메뉴 선택 => ");
            menu = in.nextInt();
            if (menu == 6) {
                System.out.println("\n프로그램 종료...");
                break;
            }
            switch (menu) {
                case 1:
                    System.out.println();
                    inputPanmae(list);
                    break;
                case 2:
                    printPanmae(list);
                    break;
                case 3:
                    searchPanmae(list);
                    break;
                case 4:
                    updatePanmae(list);
                    break;
                case 5:
                    deletePanmae(list);
                    break;
                default:
                    System.out.println("\n메뉴를 다시 입력하세요!!!\n");
                    break;
            }
        } while (true);
    }

    static void printMenu() {
        System.out.println(" ** 메뉴 **");
        System.out.println("1. 제품코드 입력");
        System.out.println("2. 제품리스트 출력");
        System.out.println("3. 제품 조회");
        System.out.println("4. 제품정보 수정");
        System.out.println("5. 제품 삭제");
        System.out.println("6. 종       료");
        System.out.println();
    }

    static void inputPanmae(LinkedList<Panmae> list) {
        Panmae obj1 = new Panmae();
        obj1.input();

        for (Panmae obj2 : list) { // ★ 향상된 for문으로 리스트의 모든 객체를 차례로 꺼냄
            if (obj2.code.equals(obj1.code)) {
                System.out.println("\n이미 존재하는 제품코드입니다!!!\n\n");
                return;
            }
        }
        obj1.process();
        list.add(obj1);
        System.out.printf("\n%s 제품코드 제품정보 입력 성공!!!\n\n", obj1.code);
    }

    static void printPanmae(LinkedList<Panmae> list) {
        if (list.size() == 0) {
            System.out.println("\n출력할 데이터가 없습니다!!!");
            return;
        }

        System.out.println("\n          *** 판매현황 ***");
        System.out.println("==========================================");
        System.out.println("제품코드  제품명    수량    단가      금액");
        System.out.println("==========================================");
        for (Panmae obj : list) {
            obj.output();
        }
        System.out.println("==========================================\n");
    }

    static void searchPanmae(LinkedList<Panmae> list) {
        System.out.print("\n조회할 제품의 제품코드 입력  => ");
        String code = in.next();

        for (Panmae obj : list) {
            if (obj.code.equals(code)) {
                System.out.println("\n==========================================");
                System.out.println("제품코드  제품명    수량    단가      금액");
                System.out.println("==========================================");
                obj.output();
                System.out.println("==========================================\n");
                return;
            }
        }
        System.out.printf("\n%s 제품코드 조회 실패!!!\n\n", code);
    }

    static void updatePanmae(LinkedList<Panmae> list) {
        System.out.print("\n수정할 제품의 제품코드 입력  => ");
        String code = in.next();

        for (Panmae obj : list) {
            if (obj.code.equals(code)) {
                System.out.print("\n수정할 제품수량 입력 => ");
                obj.su = in.nextInt();
                System.out.print("수정할 제품단가 입력 => ");
                obj.danga = in.nextInt();
                obj.process();
                System.out.printf("\n%s제품코드 제품정보 수정 성공!!!\n\n", code);
                return;
            }
        }
        System.out.printf("\n%s 제품코드 제품정보 수정 실패!!!\n\n", code);
    }

    static void deletePanmae(LinkedList<Panmae> list) {
        Panmae obj = null;
        System.out.print("\n삭제할 제품의 제품코드 입력  => ");
        String code = in.next();

        for (int i = 0; i < list.size(); i++) {
            obj = list.get(i);
            if (obj.code.equals(code)) {
                list.remove(i); // ★ 인덱스 i의 객체 삭제
                System.out.printf("\n%s 제품코드 제품정보 삭제 성공!!!\n\n", code);
                return;
            }
        }
        System.out.printf("\n%s 제품코드 제품정보 삭제 실패!!!\n\n", code);
    }
}
```

↳ 실행 결과

```text
 ** 메뉴 **
1. 제품코드 입력
2. 제품리스트 출력
3. 제품 조회
4. 제품정보 수정
5. 제품 삭제
6. 종       료

메뉴 선택 => 1⏎

제품코드 입력 => P001⏎
제품명 입력 => 사과⏎
수량 입력 => 10⏎
단가 입력 => 1000⏎

P001 제품코드 제품정보 입력 성공!!!

 ** 메뉴 **
1. 제품코드 입력
2. 제품리스트 출력
3. 제품 조회
4. 제품정보 수정
5. 제품 삭제
6. 종       료

메뉴 선택 => 1⏎

제품코드 입력 => P002⏎
제품명 입력 => 포도⏎
수량 입력 => 5⏎
단가 입력 => 2000⏎

P002 제품코드 제품정보 입력 성공!!!

 ** 메뉴 **
1. 제품코드 입력
2. 제품리스트 출력
3. 제품 조회
4. 제품정보 수정
5. 제품 삭제
6. 종       료

메뉴 선택 => 3⏎

조회할 제품의 제품코드 입력  => P002⏎

==========================================
제품코드  제품명    수량    단가      금액
==========================================
    P002  포도         5    2000     10000
==========================================

 ** 메뉴 **
1. 제품코드 입력
2. 제품리스트 출력
3. 제품 조회
4. 제품정보 수정
5. 제품 삭제
6. 종       료

메뉴 선택 => 4⏎

수정할 제품의 제품코드 입력  => P001⏎

수정할 제품수량 입력 => 20⏎
수정할 제품단가 입력 => 1000⏎

P001제품코드 제품정보 수정 성공!!!

 ** 메뉴 **
1. 제품코드 입력
2. 제품리스트 출력
3. 제품 조회
4. 제품정보 수정
5. 제품 삭제
6. 종       료

메뉴 선택 => 5⏎

삭제할 제품의 제품코드 입력  => P002⏎

P002 제품코드 제품정보 삭제 성공!!!

 ** 메뉴 **
1. 제품코드 입력
2. 제품리스트 출력
3. 제품 조회
4. 제품정보 수정
5. 제품 삭제
6. 종       료

메뉴 선택 => 2⏎

          *** 판매현황 ***
==========================================
제품코드  제품명    수량    단가      금액
==========================================
    P001  사과        20    1000     20000
==========================================

 ** 메뉴 **
1. 제품코드 입력
2. 제품리스트 출력
3. 제품 조회
4. 제품정보 수정
5. 제품 삭제
6. 종       료

메뉴 선택 => 6⏎

프로그램 종료...
```