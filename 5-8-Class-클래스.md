# 5-8. Class 클래스

### Class 객체 얻기 getClass(), forName()

> 💡 try { ... } catch (...) { ... }와 throws는 예외 처리 문법으로 뒤에서 배운다. Class.forName(), newInstance()는 이 형태로 써야 컴파일된다는 것만 알아 두자.

```java
// 파일: example/Car.java
package example;

public class Car {
}
```

```java
// 파일: example/ClassExample.java
package example;

public class ClassExample {
    public static void main(String[] args) {
        Car car = new Car();
        Class clazz1 = car.getClass(); // ★ 객체의 getClass()로 Class 객체 얻기
        System.out.println(clazz1.getName());
        System.out.println(clazz1.getSimpleName());
        System.out.println(clazz1.getPackage().getName());
        System.out.println();

        try {
            // ★ 패키지를 포함한 전체 클래스 이름(문자열)으로 Class 객체 얻기
            Class clazz2 = Class.forName("example.Car");
            System.out.println(clazz2.getName());
            System.out.println(clazz2.getSimpleName());
            System.out.println(clazz2.getPackage().getName());
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

↳ 실행 결과

```text
example.Car
Car
example

example.Car
Car
example
```

### 동적 객체 생성 newInstance()

```java
// 파일: example/Action.java
package example;

public interface Action {
    public void execute();
}
```

```java
// 파일: example/SendAction.java
package example;

public class SendAction implements Action {
    @Override
    public void execute() {
        System.out.println("데이터를 보냅니다.");
    }
}
```

```java
// 파일: example/ReceiveAction.java
package example;

public class ReceiveAction implements Action {
    @Override
    public void execute() {
        System.out.println("데이터를 받습니다.");
    }
}
```

```java
// 파일: example/NewInstanceExample.java
package example;

public class NewInstanceExample {
    public static void main(String[] args) {
        try {
            Class clazz = Class.forName("example.SendAction");
            // 비교: 위 줄 대신 아래 줄을 쓰면 ReceiveAction 객체가 생성되어 "데이터를 받습니다."가 출력됨
            // Class clazz = Class.forName("example.ReceiveAction");
            // ★ 실행 중에 문자열로 지정한 클래스(SendAction)의 객체를 생성
            Action action = (Action) clazz.newInstance();
            action.execute();
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (InstantiationException e) {
            e.printStackTrace();
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        }
    }
}
```

↳ 실행 결과

```text
데이터를 보냅니다.
```

### 리플렉션 getDeclaredConstructors(), getDeclaredFields(), getDeclaredMethods()

```java
// 파일: example/Car.java
package example;

public class Car {
    private String model;
    public String owner;

    public Car() {
    }

    public Car(String model) {
        this.model = model;
    }

    public void setModel(String model) {
        this.model = model;
    }

    public String getModel() {
        return model;
    }

    private void setOwner(String owner) {
        this.owner = owner;
    }

    public String getOwner() {
        return owner;
    }
}
```

```java
// 파일: example/ReflectionExample.java
package example;

import java.lang.reflect.*;

public class ReflectionExample {
    public static void main(String[] args) throws Exception {
        Class clazz = Class.forName("example.Car");

        System.out.println("[클래스 이름]");
        System.out.println(clazz.getName());
        System.out.println();

        System.out.println("[생성자 정보]");
        Constructor[] constructors = clazz.getDeclaredConstructors(); // ★ 선언된 생성자 2개를 배열로 얻음
        for (Constructor constructor : constructors) {
            System.out.print(constructor.getName() + "(");
            Class[] parameters = constructor.getParameterTypes();
            printParameters(parameters);
            System.out.println(")");
        }
        System.out.println();

        System.out.println("[필드 정보]");
        Field[] fields = clazz.getDeclaredFields(); // ★ private 필드(model)까지 모두 얻음
        for (Field field : fields) {
            System.out.println(field.getType().getSimpleName() + " " + field.getName());
        }
        System.out.println();

        System.out.println("[메서드 정보]");
        Method[] methods = clazz.getDeclaredMethods(); // ★ private 메서드(setOwner)도 포함
        for (Method method : methods) {
            System.out.print(method.getName() + "(");
            Class[] parameters = method.getParameterTypes();
            printParameters(parameters);
            System.out.println(")");
        }
    }

    private static void printParameters(Class[] parameters) {
        for (int i = 0; i < parameters.length; i++) {
            System.out.print(parameters[i].getName());
            if (i < (parameters.length - 1)) {
                System.out.print(",");
            }
        }
    }
}
```

↳ 실행 결과

```text
[클래스 이름]
example.Car

[생성자 정보]
example.Car()
example.Car(java.lang.String)

[필드 정보]
String model
String owner

[메서드 정보]
getOwner()
setModel(java.lang.String)
setOwner(java.lang.String)
getModel()
```

> getDeclaredMethods()가 돌려주는 메서드 순서는 정해져 있지 않아 실행 환경에 따라 달라질 수 있음