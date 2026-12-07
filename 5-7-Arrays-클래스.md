# 5-7. Arrays 클래스

| 리턴 타입 | 메서드 이름 | 설명 |
| --- | --- | --- |
| int | binarySearch(배열, 찾는값) | 전체 배열 항목에서 찾는 값이 있는 인덱스 리턴 |
| 타겟 배열 | copyOf(원본배열, 복사할길이) | 원본 배열의 0번 인덱스에서 복사할 길이만큼 복사한 배열 리턴, 복사할 길이는 원본 배열의 길이보다 커도 되며, 타겟 배열의 길이가 된다. |
| 타겟 배열 | copyOfRange(원본배열,시작인덱스, 끝인덱스) | 원본 배열의 시작 인덱스에서 끝 인덱스 바로 앞까지 복사한 배열 리턴(끝 인덱스는 포함하지 않음) |
| boolean | deepEquals(배열, 배열) | 두 배열의 깊은 비교(중첩 배열의 항목까지 비교) |
| boolean | equals(배열, 배열) | 두 배열의 얕은 비교(중첩 배열의 항목은 비교하지 않음) |
| void | fill(배열, 값) | 전체 배열 항목에 동일한 값을 저장 |
| void | fill(배열, 시작인덱스, 끝인덱스, 값) | 시작 인덱스부터 끝 인덱스 바로 앞까지의 항목에만 동일한 값을 저장(끝 인덱스는 포함하지 않음) |
| void | sort(배열) | 배열의 전체 항목을 오름차순으로 정렬 |
| String | toString(배열) | "[값1, 값2, ...]"와 같은 문자열 리턴 |

### 배열 항목 정렬 : sort(배열)

> 💡 Comparable<Member>는 객체끼리 크기를 비교하는 기준(compareTo 메서드)을 정하는 인터페이스로, Arrays.sort()가 이 기준으로 객체 배열을 정렬한다. compareTo()는 자신이 앞이면 음수, 같으면 0, 뒤면 양수를 리턴하고, String의 compareTo()는 사전 순서로 비교한다. <Member> 같은 꺾쇠 표기는 제네릭으로 8장에서 배운다.

```java
// 파일: Member.java
public class Member implements Comparable<Member> {
    String name;

    Member(String name) {
        this.name = name;
    }

    @Override
    public int compareTo(Member o) {
        return name.compareTo(o.name); // ★ 이름(문자열) 순서를 정렬 기준으로 사용
    }
}
```

```java
// 파일: SortExample.java
import java.util.Arrays;

public class SortExample {
    public static void main(String[] args) {
        int[] scores = { 99, 97, 98 };
        Arrays.sort(scores); // ★ 오름차순 정렬: 97, 98, 99
        for (int i = 0; i < scores.length; i++) {
            System.out.println("scores[" + i + "]=" + scores[i]);
        }
        System.out.println();

        String[] names = { "홍길동", "박동수", "김민수" };
        Arrays.sort(names);
        for (int i = 0; i < names.length; i++) {
            System.out.println("names[" + i + "]=" + names[i]);
        }
        System.out.println();

        Member m1 = new Member("홍길동");
        Member m2 = new Member("박동수");
        Member m3 = new Member("김민수");
        Member[] members = { m1, m2, m3 };
        Arrays.sort(members); // ★ Member의 compareTo() 기준(이름순)으로 정렬
        for (int i = 0; i < members.length; i++) {
            System.out.println("members[" + i + "].name=" + members[i].name);
        }
    }
}
```

↳ 실행 결과

```text
scores[0]=97
scores[1]=98
scores[2]=99

names[0]=김민수
names[1]=박동수
names[2]=홍길동

members[0].name=김민수
members[1].name=박동수
members[2].name=홍길동
```

### 배열 항목 검색

sort(배열) 메서드로 항목들을 오름차순으로 정렬한 후 binarySearch(배열, 찾는값) 메서드로 항목을 찾는다.

```java
import java.util.Arrays;

public class SearchExample {
    public static void main(String[] args) {
        // 기본 타입값 검색
        int[] scores = { 99, 97, 98 };
        Arrays.sort(scores);
        int index = Arrays.binarySearch(scores, 99); // ★ 정렬된 [97, 98, 99]에서 99의 인덱스: 2
        System.out.println("찾은 인덱스: " + index);

        // 문자열 검색
        String[] names = { "홍길동", "박동수", "김민수" };
        Arrays.sort(names);
        index = Arrays.binarySearch(names, "홍길동");
        System.out.println("찾은 인덱스: " + index);

        // 객체 검색
        Member m1 = new Member("홍길동");
        Member m2 = new Member("박동수");
        Member m3 = new Member("김민수");
        Member[] members = { m1, m2, m3 };
        Arrays.sort(members);
        index = Arrays.binarySearch(members, m1); // ★ 이름순 정렬 후 홍길동(m1)의 인덱스: 2
        System.out.println("찾은 인덱스: " + index);
    }
}
```

↳ 실행 결과

```text
찾은 인덱스: 2
찾은 인덱스: 2
찾은 인덱스: 2
```

### 배열 복사

copyOf(원본배열, 복사할길이), copyOfRange(원본배열, 시작인덱스, 끝인덱스)

```java
import java.util.Arrays;

public class ArrayCopyExample {
    public static void main(String[] args) {
        char[] arr1 = {'J', 'A', 'V', 'A'};

        // 방법1
        char[] arr2 = Arrays.copyOf(arr1, arr1.length); // ★ 지정한 길이만큼 복사한 새 배열 리턴
        System.out.println(Arrays.toString(arr2));

        // 방법2
        char[] arr3 = Arrays.copyOfRange(arr1, 1, 3); // ★ 끝 인덱스 3은 포함하지 않아 [A, V]
        System.out.println(Arrays.toString(arr3));

        // 방법3
        char[] arr4 = new char[arr1.length];
        System.arraycopy(arr1, 0, arr4, 0, arr1.length);
        for (int i = 0; i < arr4.length; i++) {
            System.out.println("arr4[" + i + "]=" + arr4[i]);
        }
    }
}
```

↳ 실행 결과

```text
[J, A, V, A]
[A, V]
arr4[0]=J
arr4[1]=A
arr4[2]=V
arr4[3]=A
```

### 배열 항목 비교

equals(배열, 배열), deepEquals(배열, 배열)

```java
import java.util.Arrays;

public class EqualsExample {
    public static void main(String[] args) {
        int[][] original = { {1, 2}, {3, 4} };

        // 얕은 복사후 비교
        System.out.println("[얕은 복제후 비교]");
        // ★ 얕은 복사: 안쪽 배열 {1, 2}, {3, 4}는 원본과 같은 객체를 공유
        int[][] cloned1 = Arrays.copyOf(original, original.length);
        System.out.println("배열 번지 비교: " + original.equals(cloned1));
        System.out.println("1차 배열 항목값 비교: " + Arrays.equals(original, cloned1));
        System.out.println("중첩 배열 항목값 비교: " + Arrays.deepEquals(original, cloned1));

        // 깊은 복사후 비교
        System.out.println("\n[깊은 복제후 비교]");
        int[][] cloned2 = Arrays.copyOf(original, original.length);
        cloned2[0] = Arrays.copyOf(original[0], original[0].length);
        cloned2[1] = Arrays.copyOf(original[1], original[1].length);
        System.out.println("배열 번지 비교: " + original.equals(cloned2));
        // ★ equals()는 안쪽 배열의 번지만 비교 → 번지가 달라져 false
        System.out.println("1차 배열 항목값 비교: " + Arrays.equals(original, cloned2));
        // ★ deepEquals()는 안쪽 배열의 항목값까지 비교 → true
        System.out.println("중첩 배열 항목값 비교: " + Arrays.deepEquals(original, cloned2));
    }
}
```

↳ 실행 결과

```text
[얕은 복제후 비교]
배열 번지 비교: false
1차 배열 항목값 비교: true
중첩 배열 항목값 비교: true

[깊은 복제후 비교]
배열 번지 비교: false
1차 배열 항목값 비교: false
중첩 배열 항목값 비교: true
```