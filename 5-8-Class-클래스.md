# 5-8. Class 클래스

### Class 객체 얻기 getClass(), forName()

Class 객체는 클래스의 이름, 패키지, 생성자·필드·메서드 같은 정보를 담고 있는 객체다. 객체의 getClass() 메서드로 얻거나, 패키지를 포함한 클래스 이름 문자열을 Class.forName()에 주어 얻는다.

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

Class 객체의 newInstance()를 호출하면 클래스 이름(문자열)만으로 그 클래스의 객체를 만들 수 있다. 어떤 클래스의 객체를 만들지를 코드를 작성할 때가 아니라 실행할 때 정할 수 있다.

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

> newInstance()는 Java 9부터 사용을 권장하지 않는다(deprecated). 지금은 clazz.getDeclaredConstructor().newInstance()로 쓴다.

### 리플렉션 getDeclaredConstructors(), getDeclaredFields(), getDeclaredMethods()

리플렉션은 실행 중에 클래스의 생성자, 필드, 메서드 정보를 알아내는 기능이다. getDeclaredConstructors(), getDeclaredFields(), getDeclaredMethods()는 각각 Constructor[], Field[], Method[] 배열(java.lang.reflect 패키지)로 정보를 리턴한다.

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