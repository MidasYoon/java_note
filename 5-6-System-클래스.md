# 5-6. System 클래스

운영체제와의 상호작용에 필요한 여러 기능들을 모아놓은 클래스, 정적 필드와 정적 메서드로만 구성되어 객체를 만들지 않고 사용

| System 클래스가 제공하는 기능 | 설명 |
| --- | --- |
| 표준 입출력 | 키보드로부터의 입력과 모니터로의 출력 기능 |
| 환경 변수 읽기 | 운영체제에 설정되어 있는 환경 변수를 읽어오는 기능 |
| 시스템 프로퍼티 읽기 | 프로그램의 환경 모드를 프로퍼티 형태로 읽고 쓰는 기능 |
| 현재 시각 측정 | 시스템 시계로부터 현재 시각을 읽어오는 기능 |
| 프로그램 실행 관련 기능 | 프로그램을 끝내는 기능과 가비지 컬렉터 관련 기능 |
| 보안 설정 기능 | 자바 프로그램의 보안 관리자 설정 기능(JDK 24부터 사용 불가) |
| 그 밖의 유용한 기능 | 배열을 효율적으로 복사하는 기능 등 |

## System 클래스의 필드 (표준 입출력)

System.in 필드는 표준 입력 처리, System.out 필드는 표준 출력에 사용됨

![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/84c730e4-54a9-45f4-9293-8573fc84cb67.png)

### System.in

표준 입력 필드 (타입은 InputStream)

> 💡 InputStream, InputStreamReader, BufferedReader는 키보드 같은 장치에서 데이터를 읽어 오는 입출력 스트림 클래스(java.io 패키지)로 12장 「IO 기반 입출력」에서 배운다. 여기서는 System.in을 이렇게 감싸서 읽는다는 것만 알아 두자.

- 키보드로 입력을 받는 방법
    1. System.in 필드를 가지고 InputStreamReader 객체를 생성합니다.
        
        ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/d7b7cc2e-b6dc-4efa-9d01-8c412b629b72.png)
        
    2. InputStreamReader 객체에 대해 read 메서드를 호출합니다
        
        ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/7ccc948c-a298-45ea-8d66-60c0554bd463.png)
        
    
    ```java
    // 키보드로부터 문자를 입력받는 프로그램 (1)
    import java.io.*;
    class SystemExample1 {
        public static void main(String[] args) {
            InputStreamReader reader =
                    new InputStreamReader(System.in);
            try {
                while (true) {
                    char ch = (char) reader.read(); // ★ read()는 입력된 문자 하나를 읽어 문자 코드(int)로 리턴
                    System.out.println("입력된 문자: " + ch);
                    if (ch == '.')
                        break;
                }
            } catch (IOException e) {
                System.out.println("키보드 입력 에러");
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    ab.⏎
    입력된 문자: a
    입력된 문자: b
    입력된 문자: .
    ```
    
    ---
    
    ```java
    import java.io.InputStream;
    public class SystemInExample1 {
        public static void main(String[] args) throws Exception {
            System.out.println("== 메뉴 ==");
    
            System.out.println("1. 예금 조회\n2. 예금 출금");
            System.out.println("3. 예금 입금\n4. 종료 하기");
            System.out.println("메뉴를 선택하세요: ");
    
            InputStream is = System.in;
            char inputChar = (char) is.read(); // ★ System.in.read()로 1바이트를 읽어 문자로 변환
            switch (inputChar) {
                case '1':
                    System.out.println("예금 조회를 선택하셨습니다.");
                    break;
                case '2':
                    System.out.println("예금 출금을 선택하셨습니다.");
                    break;
                case '3':
                    System.out.println("예금 입금을 선택하셨습니다.");
                    break;
                case '4':
                    System.out.println("종료 하기를 선택하셨습니다.");
                    break;
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    == 메뉴 ==
    1. 예금 조회
    2. 예금 출금
    3. 예금 입금
    4. 종료 하기
    메뉴를 선택하세요:
    2⏎
    예금 출금을 선택하셨습니다.
    ```
    
    ---
    
    ```java
    import java.io.InputStream;
    public class SystemInExample2 {
        public static void main(String[] args) throws Exception {
            InputStream is = System.in;
    
            byte[] datas = new byte[100];
    
            System.out.print("이름: ");
            int nameBytes = is.read(datas); // ★ 입력된 바이트들을 배열에 담고, 읽은 바이트 수를 리턴
            String name = new String(datas, 0, nameBytes - 2); // ★ 끝의 Enter(\r\n) 2바이트를 빼고 문자열로 변환
    
            System.out.print("하고 싶은 말: ");
            int commentBytes = is.read(datas);
            String comment = new String(datas, 0, commentBytes - 2);
    
            System.out.println("입력한 이름: " + name);
            System.out.println("입력한 하고 싶은 말: " + comment);
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    이름: 김삼순⏎
    하고 싶은 말: 내 이름은 김삼순⏎
    입력한 이름: 김삼순
    입력한 하고 싶은 말: 내 이름은 김삼순
    ```
    
- 행 단위로 표준 입력을 받는 방법
    1. System.in 필드를 가지고 BufferedReader 객체를 생성합니다.
        
        ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/b4873ca7-dab0-4905-a29b-15ae416b41b1.png)
        
    2. BufferedReader 객체에 대해 readLine 메서드를 호출합니다.
        
        ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/117e5b49-6ea2-48c1-8343-b5a5b02e423b.png)
        
    
    ```java
    // 키보드로부터 문자를 입력받는 프로그램 (2)
    import java.io.*;
    class SystemExample2 {
        public static void main(String[] args) {
            BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
            try {
                String str = reader.readLine(); // ★ readLine()은 Enter를 치기 전까지의 한 줄을 문자열로 읽음
                System.out.println("입력된 문자열: " + str);
            } catch (IOException e) {
                System.out.println("키보드 입력 에러");
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    Hello Java⏎
    입력된 문자열: Hello Java
    ```
    

### System.out 필드

표준 출력 필드 (타입은 PrintStream, OutputStream의 자식 클래스(FilterOutputStream)의 자식 클래스)

- 모니터로 출력을 하는 방법 : System.out 필드에 대해 println, print, printf 메서드를 호출
    
    ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/41afa198-ca58-4c78-8595-b3a7289deaf4.png)
    
    ```java
    import java.io.OutputStream;
    public class SystemOutExample {
        public static void main(String[] args) throws Exception {
            OutputStream os = System.out;
    
            for (byte b = 48; b < 58; b++) {
                os.write(b); // ★ write()는 바이트 값을 그대로 출력, 48~57은 문자 '0'~'9'
            }
            os.write(10); // ★ 바이트 10은 줄바꿈 문자
    
            for (byte b = 97; b < 123; b++) {
                os.write(b);
            }
            os.write(10);
    
            String hangul = "가나다라마바사아자차카타파하";
            byte[] hangulBytes = hangul.getBytes();
            os.write(hangulBytes);
    
            os.flush();
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    0123456789
    abcdefghijklmnopqrstuvwxyz
    가나다라마바사아자차카타파하
    ```
    

### System.err 필드

표준 에러 출력 필드 (타입은 PrintStream)

- err 필드의 사용 방법 : out 필드의 사용 방법과 동일
    
    ```java
    System.err.println("잘못된 포맷입니다.");
    System.err.print(-2.5);
    System.err.printf("%d", 0);
    ```
    
    ```java
    class SystemExample3 {
        public static void main(String[] args) {
            int[] arr1 = { 77, 82, 99, 100, -27, 0, 42, -35, 60, 72 };
            int[] arr2 = { 7, 0, 3, 0, -1, 2, 11, 5, 0, 9 };
            for (int cnt = 0; cnt < arr1.length; cnt++) {
                if (arr2[cnt] != 0) {
                    int result = arr1[cnt] / arr2[cnt];
                    System.out.printf("%d / %d = %d%n", arr1[cnt], arr2[cnt], result);
                } else {
                    // ★ System.err는 System.out과 같은 방법으로 쓰되 표준 에러로 출력
                    System.err.println("잘못된 연산입니다. (index=" + cnt + ")");
                }
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    77 / 7 = 11
    잘못된 연산입니다. (index=1)
    99 / 3 = 33
    잘못된 연산입니다. (index=3)
    -27 / -1 = 27
    0 / 2 = 0
    42 / 11 = 3
    -35 / 5 = -7
    잘못된 연산입니다. (index=8)
    72 / 9 = 8
    ```
    

## System 클래스의 메서드

### getenv() 메서드

환경 변수를 읽음

![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/b8f4aabb-3e43-4b31-b404-e386c0814e07.png)

```java
public class SystemEnvExample {
    public static void main(String[] args) {
        String javaHome = System.getenv("JAVA_HOME"); // ★ 환경 변수 JAVA_HOME의 값을 읽음 (없으면 null)
        System.out.println("[ JAVA_HOME ]  " + javaHome);
    }
}
```

↳ 실행 결과

```text
[ JAVA_HOME ]  C:\Program Files\Java\jdk-11.0.12
```

> 실행 환경에 따라 값이 달라짐

### getProperty() 메서드

시스템 프로퍼티를 읽음

| 키(key) | 설명 | 값(value) |
| --- | --- | --- |
| java.version | 자바의 버전 | 11.0.12 |
| java.home | 사용하는 JRE의 파일 경로 | C:\Program Files\Java\jdk-11.0.12 |
| os.name | Operating system name | Windows 10 |
| file.separator | File separator ("/" on UNIX) | \ |
| user.name | 사용자의 이름 | 사용자계정 |
| user.home | 사용자의 홈 디렉터리 | C:\Users\사용자계정 |
| user.dir | 사용자가 현재 작업 중인 디렉터리 경로 | 다양 |

- 모든 시스템 프로퍼티 한꺼번에 읽기
    - System.getProperties 메서드를 호출해서 Properties 객체를 얻음
    - Properties 객체에 대해 list 메서드를 호출
    
    ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/c2417a63-206e-4b1a-949b-121dd9bdef1e.png)
    
    ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/483f58ec-e682-4b37-8580-c0476c224108.png)
    
- 특정 시스템 프로퍼티 읽기 : 시스템 프로퍼티 이름을 가지고 System.getProperty 메서드 호출
    
    ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/6b208889-e42f-48b5-be83-247ba20a25b1.png)
    
    > 💡 Properties는 키와 값을 문자열 쌍으로 저장하는 클래스이고, Set은 값을 중복 없이 모아 두는 컬렉션이다. 컬렉션은 10장 「컬렉션 프레임워크」에서 배운다.
    
    ```java
    import java.util.Properties;
    import java.util.Set;
    public class GetPropertyExample {
        public static void main(String[] args) {
            String osName = System.getProperty("os.name"); // ★ 프로퍼티 이름(키)으로 값 하나를 읽음
            String userName = System.getProperty("user.name");
            String userHome = System.getProperty("user.home");
    
            System.out.println("운영체제 이름: " + osName);
            System.out.println("사용자 이름: " + userName);
            System.out.println("사용자 홈디렉터리: " + userHome);
    
            // 여기부터는 모든 시스템 프로퍼티를 한꺼번에 읽어 출력 (Properties, Set은 위 💡 참고)
            System.out.println("---------------------------------");
            System.out.println(" [ key ]  value");
            System.out.println("---------------------------------");
            Properties props = System.getProperties(); // ★ 모든 시스템 프로퍼티를 Properties 객체로 한꺼번에 얻음
            Set keys = props.keySet();
            for (Object objKey : keys) {
                String key = (String) objKey;
                String value = System.getProperty(key);
                System.out.println("[ " + key + " ]  " + value);
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    운영체제 이름: Windows 10
    사용자 이름: 사용자
    사용자 홈디렉터리: C:\Users\사용자
    ---------------------------------
     [ key ]  value
    ---------------------------------
    [ sun.desktop ]  windows
    [ awt.toolkit ]  sun.awt.windows.WToolkit
    [ java.specification.version ]  11
    [ sun.cpu.isalist ]  amd64
    [ sun.jnu.encoding ]  MS949
    [ java.class.path ]  .
    [ java.vm.vendor ]  Oracle Corporation
    [ sun.arch.data.model ]  64
    [ user.variant ]
    [ java.vendor.url ]  https://openjdk.java.net/
    [ user.timezone ]
    [ os.name ]  Windows 10
    [ java.vm.specification.version ]  11
    [ sun.java.launcher ]  SUN_STANDARD
    [ user.country ]  KR
    [ sun.boot.library.path ]  C:\Program Files\Java\jdk-11.0.12\bin
    [ sun.java.command ]  GetPropertyExample
    [ jdk.debug ]  release
    [ sun.cpu.endian ]  little
    [ user.home ]  C:\Users\사용자
    [ user.language ]  ko
    [ java.specification.vendor ]  Oracle Corporation
    [ java.version.date ]  2021-07-20
    [ java.home ]  C:\Program Files\Java\jdk-11.0.12
    [ file.separator ]  \
    [ java.vm.compressedOopsMode ]  Zero based
    [ line.separator ]
    
    [ java.specification.name ]  Java Platform API Specification
    [ java.vm.specification.vendor ]  Oracle Corporation
    [ java.awt.graphicsenv ]  sun.awt.Win32GraphicsEnvironment
    [ user.script ]
    [ sun.management.compiler ]  HotSpot 64-Bit Tiered Compilers
    [ java.runtime.version ]  11.0.12+8-LTS-237
    [ user.name ]  사용자
    [ path.separator ]  ;
    [ os.version ]  10.0
    [ java.runtime.name ]  Java(TM) SE Runtime Environment
    [ file.encoding ]  MS949
    [ java.vm.name ]  Java HotSpot(TM) 64-Bit Server VM
    [ java.vendor.version ]  18.9
    [ java.vendor.url.bug ]  https://bugreport.java.com/bugreport/
    [ java.io.tmpdir ]  C:\Users\사용자\AppData\Local\Temp\
    [ java.version ]  11.0.12
    [ user.dir ]  C:\Users\사용자\Java
    [ os.arch ]  amd64
    [ java.vm.specification.name ]  Java Virtual Machine Specification
    [ java.awt.printerjob ]  sun.awt.windows.WPrinterJob
    [ sun.os.patch.level ]
    [ java.library.path ]  C:\Program Files\Java\jdk-11.0.12\bin;C:\WINDOWS\Sun\Java\bin;C:\WINDOWS\system32;C:\WINDOWS;.
    [ java.vendor ]  Oracle Corporation
    [ java.vm.info ]  mixed mode
    [ java.vm.version ]  11.0.12+8-LTS-237
    [ sun.io.unicode.encoding ]  UnicodeLittle
    [ java.class.version ]  55.0
    ```
    
    > 실행 환경에 따라 값이 달라짐
    

### exit() 메서드

자바 프로그램의 실행을 끝내는 메서드

![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/7378721a-3ac2-4bc5-886d-968113fd36c1.png)

- exit()를 호출하면 그 즉시 프로그램이 끝남
    
    ```java
    // exit()로 프로그램을 끝내는 프로그램
    public class ExitSimpleExample {
        public static void main(String[] args) {
            for (int i = 1; i <= 10; i++) {
                System.out.println(i);
                if (i == 3) {
                    System.exit(0); // ★ 그 즉시 프로그램이 끝나 3까지만 출력됨
                }
            }
            System.out.println("이 줄은 실행되지 않음");
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    1
    2
    3
    ```
    
- 상태값으로 정상 종료(0)와 비정상 종료(0이 아닌 값) 구분하기
    
    ```java
    class SystemExample7 {
        public static void main(String[] args) {
            if (args.length != 2) {
                System.out.println("Usage: java SystemExample7 <정수> <정수>");
                System.exit(1); // ★ exit()를 호출하면 그 즉시 프로그램이 끝남 (0이 아닌 값은 비정상 종료)
            }
            try {
                int num1 = Integer.parseInt(args[0]);
                int num2 = Integer.parseInt(args[1]);
                int sum = num1 + num2;
                System.out.println("sum = " + sum);
                System.exit(0); // ★ 정상 종료는 0을 넘김
            } catch (NumberFormatException e) {
                System.err.println("잘못된 숫자입니다.");
                System.exit(-1);
            }
        }
    }
    ```
    
    ↳ 실행 결과 (java SystemExample7 10 20 으로 실행 시)
    
    ```text
    sum = 30
    ```
    
    ↳ 실행 결과 (인수 없이 실행 시)
    
    ```text
    Usage: java SystemExample7 <정수> <정수>
    ```
    
    ↳ 실행 결과 (java SystemExample7 10 abc 로 실행 시)
    
    ```text
    잘못된 숫자입니다.
    ```
    
- (심화) 보안 관리자로 종료 막기 (JDK 17 이전 전용)
    
    > 💡 new SecurityManager() { ... }처럼 클래스 이름 없이 부모 클래스를 바로 상속해 객체를 만드는 문법은 익명 클래스로, 7-2에서 배운다.
    
    ```java
    public class ExitExample {
        public static void main(String[] args) {
            // 보안 관리자 설정
            System.setSecurityManager(new SecurityManager() {
                @Override
                public void checkExit(int status) {
                    if (status != 5) {
                        throw new SecurityException(); // ★ 상태값이 5가 아니면 예외를 던져 종료를 막음
                    }
                }
            });
    
            for (int i = 0; i < 10; i++) {
                System.out.println(i);
                try {
                    System.exit(i); // ★ i가 5일 때만 종료가 허용되어 0~5까지만 출력됨
                } catch (SecurityException e) { }
            }
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    0
    1
    2
    3
    4
    5
    ```
    
    > JDK 11에서 실행한 결과다. SecurityManager는 Java 17부터 사용을 권장하지 않는 기능(deprecated)이 되어, JDK 18~23에서는 `-Djava.security.manager=allow` 옵션을 주어야 이 예제가 실행되고, JDK 24부터는 보안 관리자를 아예 설정할 수 없어 실행되지 않는다.

### gc() 메서드

가비지 컬렉터를 실행해 달라고 JVM에 요청하는 메서드(실제로 언제 실행할지는 JVM이 결정)

![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/599d7ceb-6928-461a-b244-07c926f584e0.png)

```java
class ResourceUser {
    ResourceUser() {
        System.out.println("시스템 자원을 할당 받습니다.");
    }

    void use() {
        System.out.println("시스템 자원을 사용합니다.");
    }

    protected void finalize() { // ★ 객체가 가비지 컬렉터에 의해 제거될 때 호출됨
        System.out.println("시스템 자원의 할당을 해제합니다.");
    }
}

class SystemExample8 {
    public static void main(String[] args) {
        ResourceUser obj = new ResourceUser();
        obj.use();
        obj = null; // ★ 참조를 끊어 객체를 가비지 컬렉션 대상으로 만듦
        System.gc(); // ★ 가비지 컬렉터 실행을 요청할 뿐, 실제 실행 시점은 보장되지 않음
    }
}
```

↳ 실행 결과

```text
시스템 자원을 할당 받습니다.
시스템 자원을 사용합니다.
시스템 자원의 할당을 해제합니다.
```

> 가비지 컬렉터가 바로 실행되지 않으면 세 번째 줄이 출력되지 않을 수도 있음(5-4 「finalize 메서드」 참고)

### runFinalization 메서드

불필요한 객체들의 finalize 메서드가 더 빨리 호출되도록 만드는 메서드

> runFinalization()과 finalize()는 사용을 권장하지 않는 기능(deprecated)이다.

![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/35082db2-7a33-4d4f-b5c9-7bd0b2672f3e.png)

### arraycopy 메서드

배열의 일부/전부를 일괄 복사하는 메서드, 2-2 「배열 복사」에서 배열을 복사할 때 사용한 바로 그 메서드다.

![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/dd04a789-798c-4367-8b9b-3c09762c8f49.png)

```java
// arraycopy 메서드의 사용 예 (1)
class SystemExample9 {
    public static void main(String[] args) {
        char[] arr1 = { '가', '나', '다', '라', '마', '바', '사', '아', '자', '차', '카', '타', '파', '하' };
        char[] arr2 = { 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k' };
        System.arraycopy(arr1, 10, arr2, 2, 3); // ★ arr1[10]부터 3개('카', '타', '파')를 arr2[2] 자리부터 복사
        for (char ch : arr2)
            System.out.println(ch);
    }
}
```

↳ 실행 결과

```text
a
b
카
타
파
f
g
h
i
j
k
```

- 같은 배열 내의 항목들을 복사하는 것도 가능
    
    ![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/121e45ff-b650-4d43-a7fe-4dfab9a212e4.png)
    
    ```java
    // arraycopy 메서드의 사용 예 (2)
    class SystemExample10 {
        public static void main(String[] args) {
            int[] arr = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
            System.arraycopy(arr, 0, arr, 3, 5); // ★ arr[0~4]를 같은 배열의 arr[3~7]에 복사 → 0 1 2 0 1 2 3 4 8 9 10
            for (int num : arr)
                System.out.println(num);
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    0
    1
    2
    0
    1
    2
    3
    4
    8
    9
    10
    ```
    

### currentTimeMillis, nanoTime() 메서드

시스템 시계로부터 현재 시각을 읽는 메서드

![](5-6-System-%ED%81%B4%EB%9E%98%EC%8A%A4/dd22a728-dd27-44bb-8958-cd3476616795.png)

```java
class SystemExample11 {
    public static void main(String[] args) {
        long time1 = System.currentTimeMillis(); // ★ 현재 시각을 밀리초(1/1000초) 단위로 읽음
        double total = 0.0;
        for (int cnt = 1; cnt < 1000000000; cnt += 2)
            if (cnt / 2 % 2 == 0)
                total += 1.0 / cnt;
            else
                total -= 1.0 / cnt;
        double pi = total * 4;
        long time2 = System.currentTimeMillis();
        System.out.println("result = " + pi);
        System.out.printf("계산에 %d ms가 소요되었습니다.%n", time2 - time1); // ★ 두 시각의 차이가 계산에 걸린 시간
    }
}
```

↳ 실행 결과

```text
result = 3.141592651589258
계산에 598 ms가 소요되었습니다.
```

> 실행할 때마다 값이 달라질 수 있음

---

```java
public class SystemTimeExample {
    public static void main(String[] args) {
        long time1 = System.nanoTime(); // ★ 나노초(10억분의 1초) 단위의 시각을 읽음

        long sum = 0; // ★ 합이 int 범위(약 21억)를 넘으므로 long으로 저장
        for (int i = 1; i <= 1000000; i++) {
            sum += i;
        }

        long time2 = System.nanoTime();

        System.out.println("1~1000000까지의 합: " + sum);
        System.out.println("계산에 " + (time2 - time1) + " 나노초가 소요되었습니다."); // ★ 두 nanoTime의 차이가 걸린 시간
    }
}
```

↳ 실행 결과

```text
1~1000000까지의 합: 500000500000
계산에 2033200 나노초가 소요되었습니다.
```

> 실행할 때마다 값이 달라질 수 있음
