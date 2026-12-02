# 1-1. JAVA 프로그램 작성

## 코드 작성 및 컴파일

### 프로그램의 작성과 실행

- 텍스트 에디터로 Java 코드를 입력한다 → 소스 파일을 만든다.
    
    ```java
    // ★ 이 소스를 HelloJava.java 파일로 저장한 뒤 javac로 컴파일
    class HelloJava {
        public static void main(String[] args) { // ★ 프로그램 실행 시작점(main 메서드)
            System.out.println("Hello, Java");
        }
    }
    ```
    
    ↳ 실행 결과
    
    ```text
    Hello, Java
    ```
    
- 컴파일러 실행 : ‘javac <원본 파일 이름.java>’을 입력하여 컴파일러를 작동시킨다. → 클래스 파일이 만들어진다.
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/d5c3ac8b-74c5-4444-b323-7e7231bf200b.png)
    
- 프로그램 실행 : ‘java <클래스 이름>’을 입력하여 인터프리터를 작동시킨다. → 프로그램이 실행된다.
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/71adb47b-aaea-42f8-b0a0-2ceaea1bf5ff.png)
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/ee9c6df8-f2a9-492d-a904-6995fa31d6a6.png)
    

### 자바 프로그램의 구성 요소

- 클래스, 메서드
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/44441dff-75df-4fe6-92a6-d3e584012b81.png)
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/33f367a6-0faf-46a1-9b83-34ee2322fef0.png)
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/b5cd3ddb-f70b-4879-b34d-43ecff4a2849.png)
    
    > 💡 main이라는 이름의 메서드 : 프로그램의 실행 시작점이 되는 메서드
    > 
    > 💡 class, public, static, void, String[] args의 의미는 3장에서 배운다. 지금은 프로그램마다 쓰는 고정 틀로 익혀 두면 된다.
    > 
- 단어 : 키워드(keyword), 식별자(identifier), 상수를 표현하는 단어
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/58ab7ad2-702e-41c5-8df5-c811fc754228.png)
    
- 여러 가지 기호 : 대괄호, 중괄호, 소괄호, 마침표, 세미콜론 등
- 데이터 : 문자열(String), 문자(character), 정수, 소수 등
- 공백문자 : 스페이스, 탭, 줄바꿈 문자, 새페이지 문자
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/9b63852e-bad9-4478-bd26-affb63d48264.png)
    
- 명령문, 부명령문(다른 명령문 안에 포함된 명령문)
- 블록 : 명령문들을 중괄호로 둘러싼 것
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/efedae7b-c177-4d2f-a837-e8b36f1a5176.png)
    
- 주석 : 프로그램의 실행에 영향을 미치지 않게 만들어진 텍스트
    
    ![](1-1-JAVA-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EC%9E%91%EC%84%B1/53428f43-ca13-463b-bf54-b5526e534b15.png)