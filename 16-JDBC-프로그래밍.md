# 16. JDBC 프로그래밍

## 데이터베이스에 대하여

### 데이터베이스란?

- 데이터베이스 : 여러 프로그램이 필요로 하는 데이터를 한 곳에 모아놓고 통합 관리하는 곳
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/ddcc2aa6-9c2d-4891-8b06-8f4e6f0d67c7.png)
    
- 여러 종류의 데이터베이스
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/23d04153-845b-4e12-becc-50054edca498.png)
    

### 테이블의 설계

- 관계형 데이터베이스의 테이블에 저장할 수 있는 데이터
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/56fd675d-e57a-4e18-bcb2-0f1b0248b333.png)
    
- 테이블을 생성하는 명령문
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/80fc4edd-cf1d-4458-aea5-b0f30b348f8e.png)
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/17f2e1eb-9b07-4f29-9f36-bbfacf5186e6.png)
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/725ca52f-14b5-4ee5-a4cc-644732099bf8.png)
    
- 테이블을 생성하는 방법
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/6abfd1da-d884-45bd-9f8e-f5f173f6dbe2.png)
    

### 데이터의 저장

- 테이블에 데이터를 저장하는 명령문
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/0156d7f8-f379-40ca-905d-4e64c344d9d6.png)
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/bdfc8aea-d76b-4d09-83c5-077e0efbd18b.png)
    

### 데이터의 조회

- 테이블의 데이터를 읽어오는 명령문
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/6f1f0db1-e697-494e-a095-bd760d064aba.png)
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/bb1fec52-9a02-45a3-81eb-a42ca1738fd8.png)
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/86fc1d11-495f-44de-8ea8-a48a4536bb6f.png)
    
- 테이블에 있는 데이터를 조회하는 방법
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/96695f37-bcf6-4e86-a752-6a7e122b8277.png)
    

### 데이터의 수정

- 테이블의 데이터를 수정하는 명령문
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/56a9f82c-9206-4cc6-a4e5-cad85ffaaad0.png)
    

### 데이터의 삭제

- 테이블의 데이터를 삭제하는 방법
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/b2fd626a-0e24-45c0-957e-81c360191855.png)
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/5923ca75-ef1a-4b73-ad06-bd6d8e0f8cb6.png)
    

## JDBC를 이용한 프로그램 작성하기

### JDBC를 이용한 프로그램의 작성 방법

- 자바 프로그램에서 데이터베이스를 사용하는 4단계의 과정
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/bdab44fc-9936-4bdf-8393-ace016122580.png)
    
- JDBC 드라이버의 로드
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/de84ad81-7e80-45be-9e9d-f8079931b075.png)
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/49cd88ce-f0a2-4afc-8f07-4eaaa0a2d742.png)
    
    > 💡 위 그림의 `com.mysql.jdbc.Driver`는 옛 MySQL 드라이버 이름이다. 이 노트의 예제는 MySQL Connector/J 8의 `com.mysql.cj.jdbc.Driver`를 쓴다. 오라클은 `Class.forName("oracle.jdbc.driver.OracleDriver");`를 사용한다(아래 「(참고) 오라클을 쓸 때」).
    
- 데이터베이스로의 연결
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/1843f15b-8ab8-46af-b814-99fdae0f39a5.png)
    
- 데이터베이스 연결 끊기
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/7afff882-0b7c-4a1a-b8a3-ff694042a923.png)
    

- 실습 준비 : 이 장의 예제는 MySQL(MariaDB)의 malldb 데이터베이스를 사용한다. 예제를 실행하기 전에 아래 SQL로 데이터베이스와 테이블을 만들어 둔다. goodsinfo는 앞 절 「데이터베이스에 대하여」에서 만든 상품 정보 테이블이고, member는 아래 「Statement의 종류」 절의 예제에서 쓴다.
    
    ```sql
    CREATE DATABASE malldb CHARACTER SET utf8mb4;
    USE malldb;
    
    create table goodsinfo (
        code char(5) not null,
        name varchar(30) not null,
        price int(8) not null,
        maker varchar(20),
        primary key(code)
    );
    insert into goodsinfo (code, name, price, maker) values('10001', '디지털 TV', 350000, 'LG');
    insert into goodsinfo (code, name, price, maker) values('10002', 'DVD 플레이어', 250000, 'LG');
    insert into goodsinfo (code, name, price, maker) values('10003', '디지털 카메라', 210000, '삼성');
    insert into goodsinfo (code, name, price, maker) values('10004', '전자사전', 180000, '아이리버');
    insert into goodsinfo (code, name, price, maker) values('10005', '벽걸이 에어컨', 400000, '삼성');
    
    create table member (
        hakbun varchar(10) primary key,
        name varchar(10),
        addr varchar(50),
        phone varchar(20)
    );
    insert into member values ('1001', '홍길동', '서울', '010-1111-1111');
    insert into member values ('1002', '김철수', '부산', '010-2222-2222');
    insert into member values ('1003', '이영희', '대구', '010-3333-3333');
    ```
    
    > 💡 연습문제(성적 처리)의 sungjuk 테이블과 CallableStatement 예제의 저장 프로시저는 각 예제 바로 앞의 SQL로 만든다. 예제를 실행하려면 MySQL Connector/J의 jar 파일(예: mysql-connector-java-8.0.27.jar)을 클래스패스에 추가해야 한다.

```java
// JDBC 드라이버를 로드하고 데이터베이스에 연결하는 프로그램
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

class JDBCExample1 {
    public static void main(String[] args) {
        Connection conn = null;
        try {
            // ★ 1단계: JDBC 드라이버를 로드
            Class.forName("com.mysql.cj.jdbc.Driver");

            // ★ 2단계: DB에 연결(데이터베이스 URL, 사용자 ID, 패스워드)
            conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/malldb", "root", "");
            System.out.println("데이터베이스에 접속했습니다.");

            // ★ 4단계: DB 연결 끊기
            conn.close();
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." + cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        }
    }
}
```

↳ 실행 결과

```text
데이터베이스에 접속했습니다.
```

- (참고) 오라클을 쓸 때
    - JDBC 드라이버의 로드와 데이터베이스로의 연결
        
        ```java
        Class.forName("oracle.jdbc.driver.OracleDriver");
        conn = DriverManager.getConnection("jdbc:oracle:thin:@192.168.0.72:1521:orcl", "scott", "123456");
        ```
        
    - 오라클 JDBC 드라이버(jar 파일) 위치
        
        ```text
        C:\app\MIT-15\product\11.2.0\dbhome_1\jdbc\lib\ojdbc6.jar
        ```
        
    - 포트 번호와 서비스 네임 확인하기
        
        ```text
        # tnsnames.ora Network Configuration File: C:\app\MIT-15\product\11.2.0\dbhome_1\network\admin\tnsnames.ora
        # Generated by Oracle configuration tools.
        
        ORCL =
          (DESCRIPTION =
            (ADDRESS = (PROTOCOL = TCP)(HOST = MIT-15-PC)(PORT = 1521))
            (CONNECT_DATA =
              (SERVER = DEDICATED)
              (SERVICE_NAME = orcl)
            )
          )
        ```
        

### JDBC로 데이터 조회하기

1. Statement 객체를 얻는다.
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/b4113c56-5555-4b00-84c3-b3eb0e28183d.png)
    
2. executeQuery 메서드를 호출
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/62c83752-0b89-4731-974d-814c42eba24a.png)
    
3. next 메서드를 호출
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/f972cd1e-c1d8-4065-ad1c-10f0996207ec.png)
    
4. getInt, getString, getFloat 메서드를 호출하여 특정 컬럼의 값을 가져온다.
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/44cd62db-90df-4246-a896-c8157aa9dd3e.png)
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/3e5f2a78-9fec-4825-9f17-97dc8cb33cee.png)
    
5. ResultSet 객체에 대해 close 메서드를 호출
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/7dbc17e3-e1bd-496b-af7d-1b2ef9f2298c.png)
    
6. Statement 객체에 대해 close 메서드를 호출
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/c35855ad-dc0f-474f-9b64-b2c79b1dfef0.png)
    

```java
// 데이터베이스의 테이블 내용을 읽는 프로그램
import java.sql.*;

class JDBCExample2 {
    public static void main(String[] args) {
        Connection conn = null;
        Statement stmt = null;
        ResultSet rs = null;
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/malldb", "root", "");
            stmt = conn.createStatement(); // ★ Statement 객체를 얻음
            // ★ select문을 실행하고 결과를 ResultSet으로 받음
            rs = stmt.executeQuery("select code, name, price, maker from goodsinfo");
            System.out.println("상품코드    상품명               가격  제조사");
            System.out.println("----------------------------------------------");
            while (rs.next()) { // ★ 다음 행이 없을 때(false)까지 한 행씩 읽음
                String code = rs.getString("code"); // ★ 현재 행에서 열 이름으로 값을 읽음
                String name = rs.getString("name");
                int price = rs.getInt("price");
                String maker = rs.getString("maker");
                System.out.printf("%-8s%-10s%10d  %s\n", code,
                        name, price, maker);
            }
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." + cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } finally {
            try {
                rs.close();
            } catch (Exception ignored) { }
            try {
                stmt.close();
            } catch (Exception ignored) { }
            try {
                conn.close();
            } catch (Exception ignored) { }
        }
    }
}
```

↳ 실행 결과

```text
상품코드    상품명               가격  제조사
----------------------------------------------
10001   디지털 TV        350000  LG
10002   DVD 플레이어      250000  LG
10003   디지털 카메라       210000  삼성
10004   전자사전          180000  아이리버
10005   벽걸이 에어컨       400000  삼성
```

---

```java
// 데이터베이스의 테이블로부터 조건에 맞는 데이터를 읽는 프로그램
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class JDBCExample3 {
    static BufferedReader in = new BufferedReader(new InputStreamReader(System.in));

    public static void main(String[] args) {
        Connection conn = null;
        Statement stmt = null;
        ResultSet rs = null;

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            conn = DriverManager.getConnection("jdbc:mysql://localhost:3306/malldb", "root", "");
            stmt = conn.createStatement();

            System.out.print("조회할 상품명 입력 => ");
            String str = in.readLine();

            // ★ 입력한 상품명을 where 조건에 이어 붙여 조회
            rs = stmt.executeQuery("select code, name, price, maker " +
                    "from goodsinfo where name='" + str + "'");
            System.out.println("\n상품코드    상품명               가격  제조사");
            System.out.println("----------------------------------------------");
            while (rs.next()) {
                String code = rs.getString("code");
                String name = rs.getString("name");
                int price = rs.getInt("price");
                String maker = rs.getString("maker");
                System.out.printf("%-8s%-10s%10d  %s\n", code, name, price, maker);
            }
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." + cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                rs.close();
            } catch (Exception ignored) { }
            try {
                stmt.close();
            } catch (Exception ignored) { }
            try {
                conn.close();
            } catch (Exception ignored) { }
        }
    }
}
```

↳ 실행 결과

```text
조회할 상품명 입력 => 디지털 TV⏎

상품코드    상품명               가격  제조사
----------------------------------------------
10001   디지털 TV        350000  LG
```

### JDBC로 데이터 입력/수정/삭제하기

1. Statement 객체를 얻는다.
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/db3df583-ad45-4861-91ac-6ea0a858e44f.png)
    
2. executeUpdate 메서드를 호출
    
    ![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/faeb3a0c-970f-43e6-bcd0-48b284953c2e.png)
    

```java
import java.sql.*;

class JDBCExample4 {
    public static void main(String[] args) {
        if (args.length != 4) {
            System.out.println(
                    "Usage: java JDBCExample4 상품코드 상품명 가격 제조사");
            return;
        }
        Connection conn = null;
        Statement stmt = null;
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            conn = DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/malldb", "root", "");
            stmt = conn.createStatement();
            // ★ insert문을 실행하고 추가된 행 수(1)를 리턴받음
            int rowNum = stmt.executeUpdate(
                    "insert into goodsinfo (code, name, price, maker) values('" +
                    args[0] + "', '" +
                    args[1] + "', " +
                    args[2] + ", '" +
                    args[3] + "');");
            System.out.println(rowNum + "행이 추가되었습니다.");
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." +
                    cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } finally {
            try {
                stmt.close();
            } catch (Exception ignored) { }
            try {
                conn.close();
            } catch (Exception ignored) { }
        }
    }
}
```

↳ 실행 결과 (`java JDBCExample4 10006 미니오븐 170000 컨벡스`로 실행 시)

```text
1행이 추가되었습니다.
```

> 💡 같은 인자로 한 번 더 실행하면 상품코드 10006이 이미 있어서 기본 키(primary key)가 겹치므로 `Duplicate entry '10006' for key 'PRIMARY'`가 출력되고 행이 추가되지 않는다. 다시 실행하려면 다른 상품코드를 쓰거나 `delete from goodsinfo where code='10006';`으로 지운 뒤 실행한다.

## Statement의 종류

같은 member 테이블을 조회·입력·수정·삭제하는 작업을 Statement, PreparedStatement, CallableStatement로 각각 해 보고 차이를 비교한다.

### Statement

- Statement : 값을 `+`와 따옴표로 SQL 문자열에 이어 붙여 실행한다. 앞 절에서 goodsinfo 테이블에 쓴 방식과 같다.

```java
import java.sql.*;

public class SelectExam {
    public static void main(String[] args) {
        Connection conn = null;
        Statement stmt = null;
        ResultSet rs = null;
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            conn = DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/malldb", "root", "");
            stmt = conn.createStatement();
            rs = stmt.executeQuery("select * from member"); // ★ member 테이블의 모든 컬럼 조회
            System.out.println("학번\t이름\t 주소\t전화번호");
            System.out.println("----------------------------------------------");
            while (rs.next()) {
                String hakbun = rs.getString("hakbun");
                String name = rs.getString("name");
                String addr = rs.getString("addr");
                String phone = rs.getString("phone");
                System.out.printf("%s\t%s\t%s\t%s\n", hakbun,
                        name, addr, phone);
            }
        } catch (ClassNotFoundException cnfe) {
            System.out.println(
                    "해당 클래스를 찾을 수 없습니다." + cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } finally {
            try {
                rs.close();
            } catch (Exception ignored) { }
            try {
                stmt.close();
            } catch (Exception ignored) { }
            try {
                conn.close();
            } catch (Exception ignored) { }
        }
    }
}
```

↳ 실행 결과

```text
학번      이름       주소     전화번호
----------------------------------------------
1001    홍길동     서울      010-1111-1111
1002    김철수     부산      010-2222-2222
1003    이영희     대구      010-3333-3333
```

---

```java
import java.io.*;
import java.sql.*;

public class InsertExam {
    public static void main(String[] args) {
        String driver = "com.mysql.cj.jdbc.Driver";
        String url = "jdbc:mysql://localhost:3306/malldb";
        Connection con = null;
        Statement stmt = null;

        String sql = "Insert Into member (hakbun, name, addr, phone) Values";
        String hakbun, name, addr, phone;

        try {
            BufferedReader br = new BufferedReader(
                    new InputStreamReader(System.in));
            System.out.println("Member 테이블에 값 추가하기 .....");
            System.out.print("학번 입력 : ");
            hakbun = br.readLine();
            System.out.print("이름 입력 : ");
            name = br.readLine();
            System.out.print("주소 입력 : ");
            addr = br.readLine();
            System.out.print("전화번호 입력 : ");
            phone = br.readLine();

            // ★ 입력값을 작은따옴표로 감싸 이어 붙여 insert문 완성
            sql += "('" + hakbun + "' , '" + name + "' , '" + addr + "' , '"
                    + phone + "')";
            System.out.println(sql);
            Class.forName(driver);
            con = DriverManager.getConnection(url, "root", "");
            stmt = con.createStatement();
            stmt.executeUpdate(sql); // ★ insert문 실행
            System.out.println("데이터베이스 연결 성공!");
        } catch (Exception e) {
            System.out.println("데이터베이스 연결 실패! = " + e.getMessage());
        } finally {
            try {
                if (stmt != null) stmt.close();
                if (con != null) con.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블에 값 추가하기 .....
학번 입력 : 1004⏎
이름 입력 : 박민수⏎
주소 입력 : 광주⏎
전화번호 입력 : 010-4444-4444⏎
Insert Into member (hakbun, name, addr, phone) Values('1004' , '박민수' , '광주' , '010-4444-4444')
데이터베이스 연결 성공!
```

---

```java
import java.io.*;
import java.sql.*;

public class UpdateExam {
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

    public static void main(String[] args) {
        Connection conn = null;
        Statement stmt = null;
        ResultSet rs = null;

        String sql = "Update member Set";

        System.out.println("Member 테이블 값 갱신하기.....");

        try {

            System.out.print("갱신할 학번 입력 => ");
            String hakbun = br.readLine();
            System.out.print("새 주소 입력 => ");
            String addr = br.readLine();
            System.out.print("새 전화번호 입력 => ");
            String phone = br.readLine();

            // ★ 새 주소·전화번호와 where 조건을 이어 붙여 update문 완성
            sql += " addr='" + addr + "', phone = '" + phone +
                    "' where hakbun ='" + hakbun + "'";

            Class.forName("com.mysql.cj.jdbc.Driver");
            conn = DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/malldb", "root", "");
            stmt = conn.createStatement();
            stmt.executeUpdate(sql); // ★ update문 실행

            System.out.println("데이터베이스 내용 갱신 성공!");
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." +
                    cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                stmt.close();
            } catch (Exception ignored) { }
            try {
                conn.close();
            } catch (Exception ignored) { }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블 값 갱신하기.....
갱신할 학번 입력 => 1004⏎
새 주소 입력 => 대전⏎
새 전화번호 입력 => 010-4444-0000⏎
데이터베이스 내용 갱신 성공!
```

---

```java
import java.io.*;
import java.sql.*;

public class DeleteExam {
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

    public static void main(String[] args) {
        Connection conn = null;
        Statement stmt = null;

        System.out.println("Member 테이블 값 삭제하기.....");

        try {

            System.out.print("삭제할 학번 입력 => ");
            String hakbun = br.readLine();

            // ★ 입력한 학번을 where 조건에 이어 붙여 delete문 완성
            String sql = "Delete from member Where hakbun ='" + hakbun + "'";

            Class.forName("com.mysql.cj.jdbc.Driver");
            conn = DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/malldb", "root", "");
            stmt = conn.createStatement();
            stmt.executeUpdate(sql); // ★ delete문 실행
            System.out.println(sql);
            System.out.println("데이터베이스 내용 삭제 성공!");
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." +
                    cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                stmt.close();
            } catch (Exception ignored) { }
            try {
                conn.close();
            } catch (Exception ignored) { }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블 값 삭제하기.....
삭제할 학번 입력 => 1004⏎
Delete from member Where hakbun ='1004'
데이터베이스 내용 삭제 성공!
```

### PreparedStatement

- PreparedStatement : 값이 들어갈 자리를 `?`로 비워 둔 SQL을 `conn.prepareStatement(sql)`로 미리 준비하고, 실행 전에 setString·setInt 등으로 `?`에 값을 채워 넣는 Statement이다. `?`는 왼쪽부터 1, 2, 3… 번호로 가리킨다.
- Statement처럼 값을 `+`와 따옴표로 SQL 문자열에 이어 붙이지 않아도 되므로 코드가 읽기 쉽다. 입력값이 SQL 문의 일부로 해석되지 않으므로 SQL 인젝션(입력값에 SQL을 섞어 넣는 공격)도 막을 수 있다.
- 값을 채운 뒤 executeUpdate()·executeQuery()를 인자 없이 호출한다.

```java
import java.io.*;
import java.sql.*;

public class PreparedInsertExam {
    public static void main(String[] args) {
        String driver = "com.mysql.cj.jdbc.Driver";
        String url = "jdbc:mysql://localhost:3306/malldb";
        Connection con = null;
        PreparedStatement pstmt = null;

        String sql = "Insert Into member (hakbun, name, addr, phone) " +
                "Values(?,?,?,?)";
        String hakbun, name, addr, phone;

        try {
            BufferedReader br = new BufferedReader(
                    new InputStreamReader(System.in));
            System.out.println("Member 테이블에 값 추가하기 .....");
            System.out.print("학번 입력 : ");
            hakbun = br.readLine();
            System.out.print("이름 입력 : ");
            name = br.readLine();
            System.out.print("주소 입력 : ");
            addr = br.readLine();
            System.out.print("전화번호 입력 : ");
            phone = br.readLine();

            Class.forName(driver);
            con = DriverManager.getConnection(url, "root", "");

            pstmt = con.prepareStatement(sql); // ★ ?가 들어 있는 SQL을 미리 준비
            pstmt.setString(1, hakbun); // ★ 첫 번째 ?에 학번 지정
            pstmt.setString(2, name);
            pstmt.setString(3, addr);
            pstmt.setString(4, phone);
            pstmt.executeUpdate();

            System.out.println("데이터베이스 연결 성공!");
        } catch (Exception e) {
            System.out.println("데이터베이스 연결 실패! = " + e.getMessage());
        } finally {
            try {
                if (pstmt != null) pstmt.close();
                if (con != null) con.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블에 값 추가하기 .....
학번 입력 : 1005⏎
이름 입력 : 최지우⏎
주소 입력 : 인천⏎
전화번호 입력 : 010-5555-5555⏎
데이터베이스 연결 성공!
```

---

```java
import java.io.*;
import java.sql.*;

public class PreparedUpdateExam {
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

    public static void main(String[] args) {
        Connection conn = null;
        PreparedStatement pstmt = null;

        System.out.println("Member 테이블 값 갱신하기.....");

        try {
            System.out.print("갱신할 학번 입력 => ");
            String hakbun = br.readLine();
            System.out.print("새 주소 입력 => ");
            String addr = br.readLine();
            System.out.print("새 전화번호 입력 => ");
            String phone = br.readLine();

            String sql = "Update member Set addr=?, phone=? where hakbun=?";

            Class.forName("com.mysql.cj.jdbc.Driver");
            conn = DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/malldb", "root", "");

            pstmt = conn.prepareStatement(sql);
            pstmt.setString(3, hakbun); // ★ 세 번째 ?(where hakbun=?)에 학번 지정
            pstmt.setString(1, addr);
            pstmt.setString(2, phone);
            pstmt.executeUpdate();

            System.out.println("데이터베이스 내용 갱신 성공!");
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다."
                    + cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                pstmt.close();
            } catch (Exception ignored) { }
            try {
                conn.close();
            } catch (Exception ignored) { }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블 값 갱신하기.....
갱신할 학번 입력 => 1005⏎
새 주소 입력 => 수원⏎
새 전화번호 입력 => 010-5555-0000⏎
데이터베이스 내용 갱신 성공!
```

---

```java
import java.io.*;
import java.sql.*;

public class PreparedDeleteExam {
    static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

    public static void main(String[] args) {
        Connection conn = null;
        PreparedStatement pstmt = null;

        System.out.println("Member 테이블 값 삭제하기.....");

        try {

            System.out.print("삭제할 학번 입력 => ");
            String hakbun = br.readLine();

            String sql = "Delete from member Where hakbun =?";

            Class.forName("com.mysql.cj.jdbc.Driver");
            conn = DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/malldb", "root", "");

            pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, hakbun); // ★ where 조건의 ?에 학번 지정
            pstmt.executeUpdate();

            System.out.println("데이터베이스 내용 삭제 성공!");
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." +
                    cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                pstmt.close();
            } catch (Exception ignored) { }
            try {
                conn.close();
            } catch (Exception ignored) { }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블 값 삭제하기.....
삭제할 학번 입력 => 1005⏎
데이터베이스 내용 삭제 성공!
```

### CallableStatement

- 저장 프로시저(stored procedure) : 여러 SQL 문을 하나로 묶고 이름을 붙여 데이터베이스에 저장해 둔 것이다. `CREATE PROCEDURE`로 만들고 `CALL 이름(…)`으로 실행한다. 아래 각 예제 앞의 SQL이 프로시저를 만드는 문장이다.
- CallableStatement : 자바에서 저장 프로시저를 호출하는 Statement이다. `conn.prepareCall("{call 프로시저이름(?, ?)}")`로 얻고, 값을 넘기는 IN 매개변수는 PreparedStatement처럼 setString 등으로 채운다.
- 결과를 돌려받는 OUT(INOUT) 매개변수는 실행 전에 registerOutParameter로 타입을 등록하고, 실행한 뒤 getString 등으로 값을 꺼낸다(CallSearchExam).

```sql
DELIMITER //
CREATE PROCEDURE call_insert(
    hakbun VARCHAR(10),
    name VARCHAR(10),
    addr VARCHAR(50),
    phone VARCHAR(20))
BEGIN
  INSERT INTO member VALUES (hakbun, name, addr, phone);
END //
DELIMITER ;
```

```java
import java.io.*;
import java.sql.*;

public class CallInsertExam {
    public static void main(String[] args) {
        String driver = "com.mysql.cj.jdbc.Driver";
        String url = "jdbc:mysql://localhost:3306/malldb";
        Connection con = null;
        CallableStatement cstmt = null;

        String sql =
                "Insert Into member (hakbun, name, addr, phone) Values(?,?,?,?)";
        String hakbun, name, addr, phone;

        try {
            BufferedReader br = new BufferedReader(
                    new InputStreamReader(System.in));
            System.out.println("Member 테이블에 값 추가하기 .....");
            System.out.print("학번 입력 : ");
            hakbun = br.readLine();
            System.out.print("이름 입력 : ");
            name = br.readLine();
            System.out.print("주소 입력 : ");
            addr = br.readLine();
            System.out.print("전화번호 입력 : ");
            phone = br.readLine();

            System.out.println(sql);
            Class.forName(driver);
            con = DriverManager.getConnection(url, "root", "");

            // ★ {call 프로시저명(?, ...)}으로 저장 프로시저 호출 준비
            cstmt = con.prepareCall("{call call_insert(?, ?, ?, ?)}");
            cstmt.setString(1, hakbun);
            cstmt.setString(2, name);
            cstmt.setString(3, addr);
            cstmt.setString(4, phone);
            cstmt.executeUpdate();

            System.out.println("데이터베이스 연결 성공!");
        } catch (Exception e) {
            System.out.println("데이터베이스 연결 실패! = " + e.getMessage());
        } finally {
            try {
                if (cstmt != null) cstmt.close();
                if (con != null) con.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블에 값 추가하기 .....
학번 입력 : 1006⏎
이름 입력 : 정다은⏎
주소 입력 : 울산⏎
전화번호 입력 : 010-6666-6666⏎
Insert Into member (hakbun, name, addr, phone) Values(?,?,?,?)
데이터베이스 연결 성공!
```

---

```sql
delimiter //
create procedure call_search(
    inout vhakbun varchar(10),
    out vname varchar(10),
    out vaddr varchar(50),
    out vphone varchar(20)
)
begin
    select hakbun, name, addr, phone INTO vhakbun, vname, vaddr, vphone
    from member
    where hakbun = vhakbun;
end //
delimiter ;
```

```java
import java.io.*;
import java.sql.*;

public class CallSearchExam {
    public static void main(String[] args) {
        String driver = "com.mysql.cj.jdbc.Driver";
        String url = "jdbc:mysql://localhost:3306/malldb";
        Connection con = null;
        CallableStatement cstmt = null;
        ResultSet rs = null;

        try {
            BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

            Class.forName(driver);
            con = DriverManager.getConnection(url, "root", "");

            System.out.print("조회할 학번 입력 => ");
            String hakbun = br.readLine();

            cstmt = con.prepareCall("{call call_search(?, ?, ?, ?)}");
            cstmt.setString(1, hakbun);
            // ★ OUT 매개변수는 실행 전에 타입을 등록
            cstmt.registerOutParameter(1, Types.VARCHAR);
            cstmt.registerOutParameter(2, Types.VARCHAR);
            cstmt.registerOutParameter(3, Types.VARCHAR);
            cstmt.registerOutParameter(4, Types.VARCHAR);
            cstmt.execute();

            System.out.println("hakbun\tname\taddr\tphone");
            System.out.println("================================");
            // ★ 실행 후 OUT 매개변수 값을 getString으로 꺼냄
            System.out.print(cstmt.getString(1) + "\t");
            System.out.print(cstmt.getString(2) + "\t");
            System.out.print(cstmt.getString(3) + "\t");
            System.out.println(cstmt.getString(4));
        } catch (Exception e) {
            System.out.println("데이터베이스 연결 실패!");
            e.printStackTrace();
        } finally {
            try {
                if (rs != null) rs.close();
                if (cstmt != null) cstmt.close();
                if (con != null) con.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

↳ 실행 결과

```text
조회할 학번 입력 => 1006⏎
hakbun  name    addr    phone
================================
1006    정다은     울산      010-6666-6666
```

---

```sql
delimiter //
create procedure call_update (
    p_hakbun varchar(10),
    p_addr varchar(50),
    p_phone varchar(20)
)
begin
    update member set addr = p_addr, phone = p_phone
    where hakbun = p_hakbun;
end //
delimiter ;
```

```java
import java.io.*;
import java.sql.*;

public class CallUpdateExam {
    public static void main(String[] args) {
        String driver = "com.mysql.cj.jdbc.Driver";
        String url = "jdbc:mysql://localhost:3306/malldb";
        Connection con = null;
        CallableStatement cstmt = null;

        String hakbun, addr, phone;

        try {
            BufferedReader br = new BufferedReader(
                    new InputStreamReader(System.in));
            System.out.println("Member 테이블 값 갱신하기.....");
            System.out.print("학번 입력 : ");
            hakbun = br.readLine();
            System.out.print("주소 입력 : ");
            addr = br.readLine();
            System.out.print("전화번호 입력 : ");
            phone = br.readLine();

            Class.forName(driver);
            con = DriverManager.getConnection(url, "root", "");

            cstmt = con.prepareCall("{call call_update(?, ?, ?)}"); // ★ call_update 프로시저 호출
            cstmt.setString(1, hakbun);
            cstmt.setString(2, addr);
            cstmt.setString(3, phone);
            cstmt.executeUpdate();

            System.out.println("데이터베이스 연결 성공!");
        } catch (Exception e) {
            System.out.println("데이터베이스 연결 실패! = " + e.getMessage());
        } finally {
            try {
                if (cstmt != null) cstmt.close();
                if (con != null) con.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블 값 갱신하기.....
학번 입력 : 1006⏎
주소 입력 : 제주⏎
전화번호 입력 : 010-6666-0000⏎
데이터베이스 연결 성공!
```

---

```sql
delimiter //
create procedure call_delete (
    p_hakbun varchar(10)
)
begin
    delete from member
    where hakbun = p_hakbun;
end //
delimiter ;
```

```java
import java.io.*;
import java.sql.*;

public class CallDeleteExam {
    public static void main(String[] args) {
        String driver = "com.mysql.cj.jdbc.Driver";
        String url = "jdbc:mysql://localhost:3306/malldb";
        Connection con = null;
        CallableStatement cstmt = null;

        String hakbun;

        try {
            BufferedReader br = new BufferedReader(
                    new InputStreamReader(System.in));
            System.out.println("Member 테이블 값 삭제하기.....");
            System.out.print("학번 입력 : ");
            hakbun = br.readLine();

            Class.forName(driver);
            con = DriverManager.getConnection(url, "root", "");

            cstmt = con.prepareCall("{call call_delete(?)}"); // ★ call_delete 프로시저 호출
            cstmt.setString(1, hakbun);
            cstmt.executeUpdate();

            System.out.println("데이터베이스 연결 성공!");
        } catch (Exception e) {
            System.out.println("데이터베이스 연결 실패! = " + e.getMessage());
        } finally {
            try {
                if (cstmt != null) cstmt.close();
                if (con != null) con.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

↳ 실행 결과

```text
Member 테이블 값 삭제하기.....
학번 입력 : 1006⏎
데이터베이스 연결 성공!
```

---

```sql
delimiter //
create procedure call_select()
begin
    select * from member
    order by hakbun;
end //
delimiter ;
```

```java
import java.sql.*;

public class CallSelectExam {
    public static void main(String[] args) {
        String driver = "com.mysql.cj.jdbc.Driver";
        String url = "jdbc:mysql://localhost:3306/malldb";
        Connection con = null;
        CallableStatement cstmt = null;
        ResultSet rs = null;

        try {
            Class.forName(driver);
            con = DriverManager.getConnection(url, "root", "");

            cstmt = con.prepareCall("{call call_select()}");
            rs = cstmt.executeQuery(); // ★ 프로시저의 SELECT 결과를 ResultSet으로 받음

            System.out.println("hakbun\tname\taddr\tphone");
            System.out.println("================================");

            while (rs.next()) {
                System.out.print(rs.getString("hakbun") + "\t");
                System.out.print(rs.getString("name") + "\t");
                System.out.print(rs.getString("addr") + "\t");
                System.out.print(rs.getString("phone") + "\n");
            }
        } catch (Exception e) {
            System.out.println("데이터베이스 연결 실패! = " + e.getMessage());
            e.printStackTrace();
        } finally {
            try {
                if (rs != null) rs.close();
                if (cstmt != null) cstmt.close();
                if (con != null) con.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

↳ 실행 결과

```text
hakbun  name    addr    phone
================================
1001    홍길동     서울      010-1111-1111
1002    김철수     부산      010-2222-2222
1003    이영희     대구      010-3333-3333
```

## 연습문제

성적 처리 시리즈 ⑦ — 12-4와 달라진 점: 성적을 파일 대신 데이터베이스(malldb의 sungjuk 테이블)에 저장하고, PreparedStatement로 입력·출력·조회·수정·삭제한다(SungjukJDBCEx). 이어서 같은 기능을 창 화면으로 만들고 막대그래프도 그린다(GUIJDBCSungjuk).

```sql
create table sungjuk (
    hakbun varchar(4) primary key,
    irum varchar(10),
    kor int(3),
    eng int(3),
    math int(3),
    tot int(3),
    avg decimal(5,2),
    grade varchar(3)
);
```

```java
// 파일: Sungjuk.java
import java.io.BufferedReader;
import java.io.InputStreamReader;

public class Sungjuk {
    String hakbun, irum;
    int kor, eng, math, tot;
    double avg;
    String grade;

    static BufferedReader in = new BufferedReader(
            new InputStreamReader(System.in));

    Sungjuk() { }

    void input() {
        try {
            System.out.print("학번 입력 => ");
            hakbun = in.readLine();
            System.out.print("이름 입력 => ");
            irum = in.readLine();
            System.out.print("국어 입력 => ");
            kor = Integer.parseInt(in.readLine());
            System.out.print("영어 입력 => ");
            eng = Integer.parseInt(in.readLine());
            System.out.print("수학 입력 => ");
            math = Integer.parseInt(in.readLine());
        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    void process() {
        tot = kor + eng + math;
        avg = tot / 3.;

        switch ((int) (avg / 10)) {
            case 10:
            case 9:
                grade = "수";
                break;
            case 8:
                grade = "우";
                break;
            case 7:
                grade = "미";
                break;
            case 6:
                grade = "양";
                break;
            default:
                grade = "가";
                break;
        }
    }

    void output() {
        System.out.printf("%6s  %-4s%6d%6d%6d%6d%8.2f%5s\n",
                hakbun, irum, kor, eng, math, tot, avg, grade);
    }
}
```

```java
// 파일: SungjukJDBCEx.java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class SungjukJDBCEx {
    static BufferedReader in = new BufferedReader(
            new InputStreamReader(System.in));
    static Connection conn = getConnection(); // ★ 연결을 한 번 만들어 모든 메뉴가 같이 씀

    public static void main(String[] args) {
        int menu;

        try {
            do {
                printMenu();
                System.out.print("메뉴 선택 => ");
                menu = Integer.parseInt(in.readLine());

                if (menu == 6) {
                    System.out.println("\n프로그램 종료...");
                    break;
                }

                switch (menu) {
                    case 1:
                        System.out.println();
                        inputSungjuk();
                        break;
                    case 2:
                        printSungjuk();
                        break;
                    case 3:
                        searchSungjuk();
                        break;
                    case 4:
                        updateSungjuk();
                        break;
                    case 5:
                        deleteSungjuk();
                        break;
                    default:
                        System.out.println("\n메뉴를 다시 입력하세요!!!\n");
                        break;
                }
            } while (true);
        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    static Connection getConnection() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            return DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/malldb", "root", "");
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." + cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        }
        return null; // 연결에 실패하면 null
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

    static void inputSungjuk() {
        int rowNum;
        Sungjuk obj = new Sungjuk();
        obj.input();
        obj.process();

        PreparedStatement pstmt = null;
        try {
            String sql = "insert into sungjuk(hakbun, irum, kor,"
                    + " eng, math, tot, avg, grade)"
                    + " values (?,?,?,?,?,?,?,?)";
            pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, obj.hakbun);
            pstmt.setString(2, obj.irum);
            pstmt.setInt(3, obj.kor);
            pstmt.setInt(4, obj.eng);
            pstmt.setInt(5, obj.math);
            pstmt.setInt(6, obj.tot);
            pstmt.setDouble(7, obj.avg); // ★ 평균(double)은 setDouble로 지정
            pstmt.setString(8, obj.grade);
            rowNum = pstmt.executeUpdate();
            if (rowNum == 1)
                System.out.printf("\n%s 학번 성적 입력 성공!!!\n\n", obj.hakbun);
            else
                System.out.printf("\n%s 학번 성적 입력 실패!!!\n\n", obj.hakbun);
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } finally {
            try {
                if (pstmt != null) pstmt.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }

    static void printSungjuk() {
        PreparedStatement pstmt = null;
        ResultSet rs = null;
        Sungjuk obj = null;

        try {
            String sql = "select * from sungjuk order by hakbun";
            pstmt = conn.prepareStatement(sql);
            rs = pstmt.executeQuery();

            System.out.println("\n             *** 성적표 ***");
            System.out.println("======================================");
            System.out.println("  학번  이름     국어  영어  수학  총점    평균  등급");
            System.out.println("======================================");

            while (rs.next()) {
                obj = new Sungjuk();
                obj.hakbun = rs.getString("hakbun");
                obj.irum = rs.getString("irum");
                obj.kor = rs.getInt("kor");
                obj.eng = rs.getInt("eng");
                obj.math = rs.getInt("math");
                obj.tot = rs.getInt("tot");
                obj.avg = rs.getDouble("avg");
                obj.grade = rs.getString("grade");
                obj.output();
            }
            System.out.println("======================================\n");
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } finally {
            try {
                if (rs != null) rs.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
            try {
                if (pstmt != null) pstmt.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }

    static void searchSungjuk() {
        PreparedStatement pstmt = null;
        ResultSet rs = null;
        Sungjuk obj = null;

        try {
            obj = new Sungjuk();
            System.out.print("\n조회할 학번 입력 => ");
            String hakbun = in.readLine();
            String sql = "select * from sungjuk where hakbun = ?";
            pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, hakbun);
            rs = pstmt.executeQuery();
            if (rs.next()) {
                obj.hakbun = rs.getString("hakbun");
                obj.irum = rs.getString("irum");
                obj.kor = rs.getInt("kor");
                obj.eng = rs.getInt("eng");
                obj.math = rs.getInt("math");
                obj.tot = rs.getInt("tot");
                obj.avg = rs.getDouble("avg");
                obj.grade = rs.getString("grade");

                System.out.println("\n======================================");
                System.out.println("  학번  이름     국어  영어  수학  총점    평균  등급");
                System.out.println("======================================");
                obj.output();
                System.out.println("======================================\n");
            } else
                System.out.printf("\n%s 학번 성적 조회 실패!!!\n\n", hakbun);
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } catch (Exception e) {
            System.out.println(e.getMessage());
        } finally {
            try {
                if (rs != null) rs.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
            try {
                if (pstmt != null) pstmt.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }

    static void updateSungjuk() {
        PreparedStatement pstmt = null;
        PreparedStatement pstmt2 = null;
        ResultSet rs = null;
        Sungjuk obj = null;
        int rowNum;

        try {
            obj = new Sungjuk();
            System.out.print("\n수정할 학번 입력 => ");
            String hakbun = in.readLine();
            String sql = "select * from sungjuk where hakbun = ?";
            pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, hakbun);
            rs = pstmt.executeQuery();

            if (rs.next()) {
                System.out.print("\n수정할 국어 점수 입력 => ");
                obj.kor = Integer.parseInt(in.readLine());
                System.out.print("수정할 영어 점수 입력 => ");
                obj.eng = Integer.parseInt(in.readLine());
                System.out.print("수정할 수학 점수 입력 => ");
                obj.math = Integer.parseInt(in.readLine());
                obj.process();

                sql = "update sungjuk set kor = ?, eng = ?, math = ?, "
                        + "tot = ?, avg = ?, grade = ? where hakbun = ?";
                pstmt2 = conn.prepareStatement(sql);
                pstmt2.setInt(1, obj.kor);
                pstmt2.setInt(2, obj.eng);
                pstmt2.setInt(3, obj.math);
                pstmt2.setInt(4, obj.tot);
                pstmt2.setDouble(5, obj.avg);
                pstmt2.setString(6, obj.grade);
                pstmt2.setString(7, hakbun);
                rowNum = pstmt2.executeUpdate();
                if (rowNum == 1)
                    System.out.printf("\n%s 학번 성적 수정 성공!!!\n\n", hakbun);
                else
                    System.out.printf("\n%s 학번 성적 수정 실패1!!!\n\n", hakbun);
            } else
                System.out.printf("\n%s 학번 성적 수정 실패2!!!\n\n", hakbun);
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } catch (Exception e) {
            System.out.println(e.getMessage());
        } finally {
            try {
                if (rs != null) rs.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
            try {
                if (pstmt != null) pstmt.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
            try {
                if (pstmt2 != null) pstmt2.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
    }

    static void deleteSungjuk() {
        PreparedStatement pstmt = null;
        int rowNum;

        try {
            System.out.print("\n삭제할 학번 입력 => ");
            String hakbun = in.readLine();
            String sql = "delete from sungjuk where hakbun = ?";
            pstmt = conn.prepareStatement(sql);
            pstmt.setString(1, hakbun);
            rowNum = pstmt.executeUpdate();
            if (rowNum == 1)
                System.out.printf("\n%s 학번 성적 삭제 성공!!!\n\n", hakbun);
            else
                System.out.printf("\n%s 학번 성적 삭제 실패!!!\n\n", hakbun);
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        } catch (Exception e) {
            System.out.println(e.getMessage());
        } finally {
            try {
                if (pstmt != null) pstmt.close();
            } catch (Exception e) {
                System.out.println(e.getMessage());
            }
        }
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

학번 입력 => 0001⏎
이름 입력 => 홍길동⏎
국어 입력 => 90⏎
영어 입력 => 80⏎
수학 입력 => 70⏎

0001 학번 성적 입력 성공!!!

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
  학번  이름     국어  영어  수학  총점    평균  등급
======================================
  0001  홍길동     90    80    70   240   80.00    우
======================================

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 3⏎

조회할 학번 입력 => 0001⏎

======================================
  학번  이름     국어  영어  수학  총점    평균  등급
======================================
  0001  홍길동     90    80    70   240   80.00    우
======================================

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 4⏎

수정할 학번 입력 => 0001⏎

수정할 국어 점수 입력 => 95⏎
수정할 영어 점수 입력 => 85⏎
수정할 수학 점수 입력 => 75⏎

0001 학번 성적 수정 성공!!!

** 메뉴 **
1. 성적 입력
2. 성적 출력
3. 성적 조회
4. 성적 수정
5. 성적 삭제
6. 종       료

메뉴 선택 => 5⏎

삭제할 학번 입력 => 0001⏎

0001 학번 성적 삭제 성공!!!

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

```java
// 파일: Sungjuk.java
import java.io.BufferedReader;
import java.io.InputStreamReader;

public class Sungjuk {
    String hakbun, irum;
    int kor, eng, math, tot;
    double avg;
    String grade;

    static BufferedReader in = new BufferedReader(
            new InputStreamReader(System.in));

    Sungjuk() { }

    void input() {
        try {
            System.out.print("학번 입력 => ");
            hakbun = in.readLine();
            System.out.print("이름 입력 => ");
            irum = in.readLine();
            System.out.print("국어 입력 => ");
            kor = Integer.parseInt(in.readLine());
            System.out.print("영어 입력 => ");
            eng = Integer.parseInt(in.readLine());
            System.out.print("수학 입력 => ");
            math = Integer.parseInt(in.readLine());
        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

    void process() {
        tot = kor + eng + math;
        avg = tot / 3.;

        switch ((int) (avg / 10)) {
            case 10:
            case 9:
                grade = "수";
                break;
            case 8:
                grade = "우";
                break;
            case 7:
                grade = "미";
                break;
            case 6:
                grade = "양";
                break;
            default:
                grade = "가";
                break;
        }
    }

    void output() {
        System.out.printf("%6s  %-4s%6d%6d%6d%6d%8.2f%5s\n",
                hakbun, irum, kor, eng, math, tot, avg, grade);
    }
}
```

```java
// 파일: DrawingPanel.java
import java.awt.*;
import javax.swing.*;

class DrawingPanel extends JPanel {
    int korean, english, math;

    public void paint(Graphics g) {
        g.clearRect(0, 0, getWidth(), getHeight());
        g.drawLine(50, 250, 350, 250);
        for (int cnt = 1; cnt < 11; cnt++) {
            g.drawString(cnt * 10 + "", 25, 255 - 20 * cnt);
            g.drawLine(50, 250 - 20 * cnt, 350, 250 - 20 * cnt);
        }
        g.drawLine(50, 20, 50, 250);
        g.drawString("국어", 100, 270);
        g.drawString("영어", 200, 270);
        g.drawString("수학", 300, 270);
        g.setColor(Color.RED);
        // ★ 점수 × 2 높이의 막대(100점이면 200픽셀)
        if (korean > 0)
            g.fillRect(110, 250 - korean * 2, 10, korean * 2);
        if (english > 0)
            g.fillRect(210, 250 - english * 2, 10, english * 2);
        if (math > 0)
            g.fillRect(310, 250 - math * 2, 10, math * 2);
    }

    void setScores(int korean, int english, int math) {
        this.korean = korean;
        this.english = english;
        this.math = math;
    }
}
```

```java
// 파일: EventActionListener.java
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import javax.swing.JTable;
import javax.swing.JTextField;
import javax.swing.table.DefaultTableModel;

public class EventActionListener implements ActionListener {
    JTable table;
    JTextField txtHakbun, txtIrum, txtKor, txtEng, txtMath;
    DrawingPanel drawingPanel;

    static Connection con = getConnection();

    EventActionListener() { }

    EventActionListener(JTable table) {
        this.table = table;
    }

    EventActionListener(JTable table, DrawingPanel drawingPanel) {
        this.table = table;
        this.drawingPanel = drawingPanel;
    }

    EventActionListener(JTable table, JTextField txtHakbun, JTextField txtKor,
            JTextField txtEng, JTextField txtMath) {
        this.table = table;
        this.txtHakbun = txtHakbun;
        this.txtKor = txtKor;
        this.txtEng = txtEng;
        this.txtMath = txtMath;
    }

    EventActionListener(JTable table, JTextField txtHakbun, JTextField txtIrum,
            JTextField txtKor, JTextField txtEng, JTextField txtMath) {
        this.table = table;
        this.txtHakbun = txtHakbun;
        this.txtIrum = txtIrum;
        this.txtKor = txtKor;
        this.txtEng = txtEng;
        this.txtMath = txtMath;
    }

    public void actionPerformed(ActionEvent e) {
        if (e.getActionCommand().equals("조회")) {
            select();
        } else if (e.getActionCommand().equals("추가")) {
            insert();
        } else if (e.getActionCommand().equals("삭제")) {
            delete();
        } else if (e.getActionCommand().equals("수정")) {
            update();
        } else {
            drawing();
        }
    }

    static Connection getConnection() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            return DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/malldb", "root", "");
        } catch (ClassNotFoundException cnfe) {
            System.out.println("해당 클래스를 찾을 수 없습니다." + cnfe.getMessage());
        } catch (SQLException se) {
            System.out.println(se.getMessage());
        }
        return null; // 연결에 실패하면 null
    }

    void select() {
        PreparedStatement pstmt = null;
        ResultSet rs = null;

        DefaultTableModel model = (DefaultTableModel) table.getModel();
        int rowNum = model.getRowCount();
        for (int i = 0; i < rowNum; i++)
            model.removeRow(0);

        try {
            String[] arr = new String[8];
            String sql = "select * from sungjuk order by hakbun";

            pstmt = con.prepareStatement(sql);
            rs = pstmt.executeQuery();

            while (rs.next()) {
                arr[0] = rs.getString("hakbun");
                arr[1] = rs.getString("irum");
                arr[2] = Integer.toString(rs.getInt("kor"));
                arr[3] = Integer.toString(rs.getInt("eng"));
                arr[4] = Integer.toString(rs.getInt("math"));
                arr[5] = Integer.toString(rs.getInt("tot"));
                arr[6] = Double.toString(rs.getDouble("avg"));
                arr[7] = rs.getString("grade");
                model.addRow(arr);
            }
        } catch (Exception e) {
            System.out.println(e.getMessage());
            e.printStackTrace();
        } finally {
            try { rs.close(); } catch (Exception ignored) { }
            try { pstmt.close(); } catch (Exception ignored) { }
        }
    }

    void insert() {
        Sungjuk obj = new Sungjuk();
        obj.hakbun = txtHakbun.getText().trim();
        obj.irum = txtIrum.getText().trim();
        obj.kor = Integer.parseInt(txtKor.getText().trim());
        obj.eng = Integer.parseInt(txtEng.getText().trim());
        obj.math = Integer.parseInt(txtMath.getText().trim());
        obj.process();

        String[] arr = new String[8];
        arr[0] = obj.hakbun;
        arr[1] = obj.irum;
        arr[2] = Integer.toString(obj.kor);
        arr[3] = Integer.toString(obj.eng);
        arr[4] = Integer.toString(obj.math);
        arr[5] = Integer.toString(obj.tot);
        arr[6] = Double.toString(obj.avg);
        arr[7] = obj.grade;

        DefaultTableModel model = (DefaultTableModel) table.getModel();

        PreparedStatement pstmt = null;
        String sql = null;
        int rowNum;

        try {
            sql = "insert into sungjuk values (?, ?, ?, ?, ?, ?, ?, ?)";

            System.out.println(sql);
            pstmt = con.prepareStatement(sql);
            pstmt.setString(1, obj.hakbun);
            pstmt.setString(2, obj.irum);
            pstmt.setInt(3, obj.kor);
            pstmt.setInt(4, obj.eng);
            pstmt.setInt(5, obj.math);
            pstmt.setInt(6, obj.tot);
            pstmt.setDouble(7, obj.avg);
            pstmt.setString(8, obj.grade);

            rowNum = pstmt.executeUpdate();

            if (rowNum == 0)
                System.out.println("데이터 추가 실패!");
            else {
                model.addRow(arr); // ★ DB 추가에 성공하면 표에도 행 추가
                System.out.println("데이터 추가 성공!");
                txtHakbun.setText("");
                txtIrum.setText("");
                txtKor.setText("");
                txtEng.setText("");
                txtMath.setText("");
            }
        } catch (Exception e1) {
            System.out.println("데이터 추가 실패! : " + e1.getMessage());
        } finally {
            try { pstmt.close(); } catch (Exception ignored) { }
        }
    }

    void delete() {
        int row = table.getSelectedRow();
        if (row == -1)
            return;

        DefaultTableModel model = (DefaultTableModel) table.getModel();
        String hakbun = model.getValueAt(row, 0).toString().trim();
        System.out.println("학번 : " + hakbun);

        PreparedStatement pstmt = null;
        String sql = null;
        int rowNum;

        try {
            sql = "delete from sungjuk where hakbun = ?";

            pstmt = con.prepareStatement(sql);
            pstmt.setString(1, hakbun);
            rowNum = pstmt.executeUpdate();
            if (rowNum == 0)
                System.out.println("데이터베이스 삭제 실패!");
            else {
                model.removeRow(row); // ★ DB 삭제에 성공하면 표에서도 행 삭제
                System.out.println("데이터베이스 삭제 성공!");
            }
        } catch (Exception e1) {
            System.out.println("데이터베이스 삭제 실패! : " + e1.getMessage());
        } finally {
            try { pstmt.close(); } catch (Exception ignored) { }
        }
    }

    void update() {
        int i, rowNum, rowCount;
        String tableHakbun = null;
        DefaultTableModel model = (DefaultTableModel) table.getModel();
        Sungjuk obj = new Sungjuk();

        obj.hakbun = txtHakbun.getText().trim();
        obj.kor = Integer.parseInt(txtKor.getText().trim());
        obj.eng = Integer.parseInt(txtEng.getText().trim());
        obj.math = Integer.parseInt(txtMath.getText().trim());
        obj.process();

        PreparedStatement pstmt = null;
        String sql = null;

        try {
            sql = "update sungjuk set kor = ?, eng = ?, math = ?, tot = ?, avg = ?, "
                    + "grade = ? where hakbun = ?";
            System.out.println("sql : " + sql);
            pstmt = con.prepareStatement(sql);
            pstmt.setInt(1, obj.kor);
            pstmt.setInt(2, obj.eng);
            pstmt.setInt(3, obj.math);
            pstmt.setInt(4, obj.tot);
            pstmt.setDouble(5, obj.avg);
            pstmt.setString(6, obj.grade);
            pstmt.setString(7, obj.hakbun);
            rowNum = pstmt.executeUpdate();

            if (rowNum == 0)
                System.out.println("데이터베이스 수정 실패!");
            else {
                rowCount = model.getRowCount();
                for (i = 0; i < rowCount; i++) {
                    tableHakbun = model.getValueAt(i, 0).toString().trim();
                    if (tableHakbun.equals(obj.hakbun)) {
                        model.setValueAt(obj.kor, i, 2);
                        model.setValueAt(obj.eng, i, 3);
                        model.setValueAt(obj.math, i, 4);
                        model.setValueAt(obj.tot, i, 5);
                        model.setValueAt(obj.avg, i, 6);
                        model.setValueAt(obj.grade, i, 7);
                        break;
                    }
                }
                System.out.println("데이터베이스 수정 성공!=" + rowNum);
                txtHakbun.setText("");
                txtKor.setText("");
                txtEng.setText("");
                txtMath.setText("");
            }
        } catch (Exception e1) {
            System.out.println("데이터베이스 연결 실패!" + e1.getMessage());
        } finally {
            try { pstmt.close(); } catch (Exception ignored) { }
            select();
        }
    }

    void drawing() {
        int row = table.getSelectedRow();
        if (row == -1)
            return;

        DefaultTableModel model = (DefaultTableModel) table.getModel();
        int kor = Integer.parseInt(model.getValueAt(row, 2).toString().trim());
        int eng = Integer.parseInt(model.getValueAt(row, 3).toString().trim());
        int math = Integer.parseInt(model.getValueAt(row, 4).toString().trim());
        drawingPanel.setScores(kor, eng, math);
        drawingPanel.repaint();
    }
}
```

```java
// 파일: GUIJDBCSungjuk.java
import java.awt.BorderLayout;
import java.awt.Container;
import java.awt.Dimension;

import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.JScrollPane;
import javax.swing.JTable;
import javax.swing.JTextField;
import javax.swing.table.DefaultTableModel;
import javax.swing.table.TableColumn;

public class GUIJDBCSungjuk {
    public static void main(String[] args) {
        JFrame frame = new JFrame("성적 프로그램");
        frame.setPreferredSize(new Dimension(450, 600));
        frame.setLocation(300, 50);
        Container contentPane = frame.getContentPane();

        String[] colNames = { "학번", "이름", "국어", "영어", "수학", "총점", "평균", "등급" };
        DefaultTableModel model = new DefaultTableModel(colNames, 0);
        JTable table = new JTable(model);

        int[] widths = {70, 70, 50, 50, 50, 50, 50, 50};
        for (int i = 0; i < widths.length; i++) {
            TableColumn column = table.getColumnModel().getColumn(i);
            column.setPreferredWidth(widths[i]);
        }

        contentPane.add(new JScrollPane(table), BorderLayout.CENTER);

        JTextField hakbun = new JTextField(5);
        JTextField irum = new JTextField(5);
        JTextField kor = new JTextField(3);
        JTextField eng = new JTextField(3);
        JTextField math = new JTextField(3);

        JButton button1 = new JButton("조회");
        JButton button2 = new JButton("추가");
        JButton button3 = new JButton("삭제");
        JButton button4 = new JButton("수정");
        JButton button5 = new JButton("그래프");

        JPanel panel1 = new JPanel();
        panel1.add(new JLabel("학번"));
        panel1.add(hakbun);
        panel1.add(new JLabel(" 이름"));
        panel1.add(irum);
        panel1.add(new JLabel(" 국어"));
        panel1.add(kor);
        panel1.add(new JLabel(" 영어"));
        panel1.add(eng);
        panel1.add(new JLabel(" 수학"));
        panel1.add(math);

        JPanel panel2 = new JPanel();
        panel2.add(button1);
        panel2.add(button2);
        panel2.add(button3);
        panel2.add(button4);
        panel2.add(button5);

        DrawingPanel drawingPanel = new DrawingPanel();
        drawingPanel.setPreferredSize(new Dimension(300, 300));

        JPanel panel4 = new JPanel(new BorderLayout());
        panel4.add(panel1, BorderLayout.NORTH);
        panel4.add(panel2, BorderLayout.CENTER);
        panel4.add(drawingPanel, BorderLayout.SOUTH);

        contentPane.add(panel4, BorderLayout.SOUTH);

        // ★ 버튼마다 필요한 컴포넌트를 넘겨 같은 리스너 클래스로 처리
        button1.addActionListener(new EventActionListener(table));
        button2.addActionListener(new EventActionListener(table, hakbun, irum, kor, eng, math));
        button3.addActionListener(new EventActionListener(table));
        button4.addActionListener(new EventActionListener(table, hakbun, kor, eng, math));
        button5.addActionListener(new EventActionListener(table, drawingPanel));

        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.pack();
        frame.setVisible(true);
    }
}
```

↳ 실행 결과 (0001 홍길동 90 80 70 추가 → 조회 → 95 85 75로 수정 → 그래프 → 삭제 시)

```text
insert into sungjuk values (?, ?, ?, ?, ?, ?, ?, ?)
데이터 추가 성공!
sql : update sungjuk set kor = ?, eng = ?, math = ?, tot = ?, avg = ?, grade = ? where hakbun = ?
데이터베이스 수정 성공!=1
학번 : 0001
데이터베이스 삭제 성공!
```

> 성적표와 그래프는 콘솔이 아니라 창에 표시됨(아래 그림)

↳ 실행 화면 (0001 홍길동 90 80 70 추가 → 조회 후)

![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/gui-sungjuk-select.png)

↳ 실행 화면 (95 85 75로 수정 → 표에서 행 선택 → 그래프 클릭 후)

![](16-JDBC-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/gui-sungjuk-graph.png)