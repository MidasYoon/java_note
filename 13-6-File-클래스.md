# 13-6. File 클래스

(파일의 내용이 아니라) 파일 자체를 관리하는 클래스

## 파일/디렉토리 정보 가져오기

### File 객체 생성

![](13-6-File-%ED%81%B4%EB%9E%98%EC%8A%A4/ee3efabc-df9f-4e6a-9c9b-355ba0c6f36a.png)

### 파일/디렉토리 정보를 가져오는 메서드 호출

![](13-6-File-%ED%81%B4%EB%9E%98%EC%8A%A4/b6606a82-7a15-4c5d-8199-a7a6c764c605.png)

![](13-6-File-%ED%81%B4%EB%9E%98%EC%8A%A4/ba17a344-0071-42b7-86d2-1bf2f772b872.png)

```java
String name = file.getName(); // 이름을 리턴
long size = file.length(); // 크기를 리턴
long time = file.lastModified(); // 최종 수정일시를 리턴
boolean readMode = file.canRead(); // 읽기 가능 여부를 리턴
boolean writeMode = file.canWrite(); // 쓰기 가능 여부를 리턴
boolean hiddenMode = file.isHidden(); // 숨김 여부를 리턴
String parent = file.getParent(); // 부모 디렉토리 경로명을 리턴
```

![](13-6-File-%ED%81%B4%EB%9E%98%EC%8A%A4/dc5d6dc9-4f57-44bf-84dd-d1fc4e461bee.png)

| 리턴 | 메서드 | 설명 |
| --- | --- | --- |
| boolean | canExecute() | 실행할 수 있는 파일인지 여부 |
| boolean | canRead() | 읽을 수 있는 파일인지 여부 |
| boolean | canWrite() | 수정 및 저장할 수 있는 파일인지 여부 |
| boolean | exists() | 디렉토리 또는 파일이 파일 시스템에 존재하는지 여부 |
| String | getName() | 파일의 이름을 리턴 |
| String | getParent() | 부모 디렉토리를 리턴 |
| File | getParentFile() | 부모 디렉토리를 File 객체로 생성 후 리턴 |
| String | getPath() | 전체 경로를 리턴 |
| boolean | isDirectory() | 디렉토리인지 여부 |
| boolean | isFile() | 파일인지 여부 |
| boolean | isHidden() | 숨김 파일인지 여부 |
| long | lastModified() | 마지막 수정 날짜 및 시간을 리턴 |
| long | length() | 파일의 크기를 리턴 |
| String[] | list() | 디렉토리에 포함된 파일 및 서브 디렉토리 목록 전부를 String 배열로 리턴 |
| String[] | list(FilenameFilter Filter) | 디렉토리에 포함된 파일 및 서브 디렉토리 목록 중에 FilenameFilter에 맞는 것만 String 배열로 리턴 |
| File[] | listFiles() | 디렉토리에 포함된 파일 및 서브 디렉토리 목록 전부를 File 배열로 리턴 |
| File[] | listFiles(FilenameFilter filter) | 디렉토리에 포함된 파일 및 서브 디렉토리 목록 중에 FilenameFilter에 맞는 것만 File 배열로 리턴 |

```java
import java.io.File;
import java.net.URI;
import java.text.SimpleDateFormat;
import java.util.Date;

public class FileExample {
    public static void main(String[] args) throws Exception {
        File dir = new File("C:/Temp/Dir");
        File file1 = new File("C:/Temp/file1.txt");
        File file2 = new File("C:/Temp/file2.txt");
        File file3 = new File(new URI("file:///C:/Temp/file3.txt")); // ★ 파일 경로를 URI 객체로 생성해서 매개값으로 제공해도 됨

        if (dir.exists() == false) { dir.mkdirs(); } // ★ 없으면 경로상의 모든 디렉토리 생성
        if (file1.exists() == false) { file1.createNewFile(); }
        if (file2.exists() == false) { file2.createNewFile(); }
        if (file3.exists() == false) { file3.createNewFile(); }

        File temp = new File("C:/Temp");
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd   a   HH:mm");
        File[] contents = temp.listFiles(); // ★ 디렉토리 안의 파일·디렉토리 목록
        System.out.println("날짜              시간         형태       크기    이름");
        System.out.println("-------------------------------------------------------------------");
        for (File file : contents) {
            System.out.print(sdf.format(new Date(file.lastModified())));
            if (file.isDirectory()) {
                System.out.print("\t<DIR>\t\t\t" + file.getName());
            } else {
                System.out.print("\t\t\t" + file.length() + "\t" + file.getName());
            }
            System.out.println();
        }
    }
}
```

↳ 실행 결과 (C:/Temp에 다른 파일이 없을 때)

```text
날짜              시간         형태       크기    이름
-------------------------------------------------------------------
2026-11-30   오후   23:08 <DIR>                   Dir
2026-11-30   오후   23:08                 0       file1.txt
2026-11-30   오후   23:08                 0       file2.txt
2026-11-30   오후   23:08                 0       file3.txt
```

> 실행할 때마다 값이 달라질 수 있음

---

```java
// 현재 디렉토리의 서브디렉토리와 파일 목록을 출력하는 프로그램
import java.io.*;
import java.util.*;
class FileExample1 {
    public static void main(String[] args) {
        File file = new File(".");
        File[] arr = file.listFiles(); // ★ 현재 디렉토리(".")의 목록
        for (int cnt = 0; cnt < arr.length; cnt++) {
            String name = arr[cnt].getName();
            if (arr[cnt].isFile()) // ★ 파일이면 크기, 디렉토리면 <DIR> 출력
                System.out.printf("%-25s%7d ", name, arr[cnt].length());
            else
                System.out.printf("%-25s   <DIR> ", name);
            long time = arr[cnt].lastModified();
            GregorianCalendar calendar = new GregorianCalendar();
            calendar.setTimeInMillis(time);
            System.out.printf("%1$tF %1$tT%n", calendar);
        }
    }
}
```

↳ 실행 결과 (abc.txt, poem.txt, Dir 폴더가 있는 폴더에서 실행 시)

```text
abc.txt                        3 2026-12-01 22:11:21
Dir                         <DIR> 2026-12-01 22:11:21
FileExample1.class          1120 2026-12-01 22:11:21
poem.txt                      81 2026-12-01 22:11:21
```

> 폴더 내용과 실행 시각에 따라 결과가 달라짐

## 파일/디렉토리 생성/삭제하기

| 리턴 | 메서드 | 설명 |
| --- | --- | --- |
| boolean | createNewFile() | 새로운 파일을 생성 |
| boolean | mkdir() | 새로운 디렉토리를 생성 |
| boolean | mkdirs() | 경로상에 없는 모든 디렉토리를 생성 |
| boolean | delete() | 파일 또는 디렉토리 삭제 |

### 파일을 생성하고 삭제하는 메서드

![](13-6-File-%ED%81%B4%EB%9E%98%EC%8A%A4/d333aff6-6a33-4252-a3f0-ecfa8e74a61a.png)

### 디렉토리를 생성하고 삭제하는 메서드

![](13-6-File-%ED%81%B4%EB%9E%98%EC%8A%A4/a7311fa7-22fc-4462-9a2c-bbaffdaf3b75.png)

### 임시 파일을 생성하는 메서드

![](13-6-File-%ED%81%B4%EB%9E%98%EC%8A%A4/15c0b205-976d-4927-b5ed-9e311efe7757.png)

```java
// 임시 파일을 생성해서 사용하는 프로그램
import java.io.*;
class FileExample2 {
    public static void main(String[] args) {
        FileWriter writer = null;
        try {
            // ★ 현재 디렉토리에 tmp로 시작하는 .txt 임시 파일 생성
            File file = File.createTempFile("tmp", ".txt", new File("."));
            writer = new FileWriter(file);
            writer.write('자');
            writer.write('바');
        } catch (IOException ioe) {
            System.out.println("임시 파일에 쓸 수 없습니다.");
        } finally {
            try {
                writer.close();
            } catch (Exception e) {}
        }
    }
}
```

↳ 실행 결과

```text
(출력 없음)
```