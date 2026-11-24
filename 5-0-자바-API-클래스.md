# 5. 자바 API 클래스

### JDK 라이브러리

JDK에 포함된 미리 만들어진 소프트웨어(클래스&인터페이스)들의 모음

![](5-0-%EC%9E%90%EB%B0%94-API-%ED%81%B4%EB%9E%98%EC%8A%A4/8de27b6a-6dec-4613-8a61-2c3edd706654.png)

### JDK 라이브러리에 대한 API

[http://docs.oracle.com/javase/8/docs/api/index.html](http://docs.oracle.com/javase/8/docs/api/index.html)

![](5-0-%EC%9E%90%EB%B0%94-API-%ED%81%B4%EB%9E%98%EC%8A%A4/6aeb2ba4-4448-4e77-a709-b77cf62ce82f.png)

### 자바 클래스의 상속 계층 구조

![](5-0-%EC%9E%90%EB%B0%94-API-%ED%81%B4%EB%9E%98%EC%8A%A4/0a76ec3f-f5b3-45a8-a11e-13a4b725ae55.png)

```text
Object
├─ [java.lang]
│   ├─ Class
│   ├─ Math
│   ├─ Number ─┬─ Byte, Short, Integer, Long
│   │          └─ Float, Double
│   ├─ Character
│   ├─ Boolean
│   ├─ String
│   ├─ StringBuffer
│   └─ StringBuilder
├─ [java.util]
│   ├─ Arrays
│   ├─ Calendar ─── GregorianCalendar
│   ├─ Objects
│   ├─ StringTokenizer
│   └─ Random
├─ [java.text]
│   └─ Format ─┬─ NumberFormat ─── DecimalFormat
│              ├─ DateFormat ───── SimpleDateFormat
│              └─ MessageFormat
└─ [java.time]
    ├─ LocalDate
    ├─ LocalTime
    ├─ LocalDateTime
    └─ ZonedDateTime
```

> [ ] 안은 클래스가 들어 있는 패키지 이름이다.

| 클래스 | 패키지 | 용도 |
| --- | --- | --- |
| String | java.lang | 문자열을 저장하고 여러 가지 정보를 얻을 때 사용 |
| StringBuffer, StringBuilder | java.lang | 문자열을 저장하고 내부 문자열을 조작할 때 사용 |
| Math | java.lang | 수학 함수를 이용할 때 사용 |
| Object | java.lang | 자바 클래스의 최상위 클래스로 사용 |
| Wrapper(포장) 클래스: Byte, Short, Character, Integer, Long, Float, Double, Boolean | java.lang | 기본 타입의 데이터를 갖는 객체를 만들 때 사용, 문자열을 기본 타입으로 변환할 때 사용, 입력값 검사에 사용 |
| System | java.lang | 표준 입력 장치(키보드)로부터 데이터를 입력받을 때 사용, 표준 출력 장치(모니터)로 출력하기 위해 사용, 자바 가상 기계를 종료시킬 때 사용, 쓰레기 수집기를 실행 요청할 때 사용 |
| Class | java.lang | 클래스를 메모리로 로딩할 때 사용 |
| StringTokenizer | java.util | 특정 문자로 구분된 문자열을 뽑아낼 때 사용 |
| Calendar | java.util | 운영체제의 날짜와 시간을 얻을 때 사용 |
| Date | java.util | 날짜와 시간 정보를 저장하는 클래스 |
| Random | java.util | 난수를 얻을 때 사용 |
| Objects | java.util | 객체 비교, 널(null) 여부 등을 조사할 때 사용 |
| Arrays | java.util | 배열을 조작(비교, 복사, 정렬, 찾기)할 때 사용 |