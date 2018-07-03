Welcome to the SpringBootShell wiki!

SpringBoot와 Shell이 통합된 SpringBoot Shell을 사용하여 간단한 쉘 어플리케이션을 만들어본다.

먼저 <https://start.spring.io/>에서 Spring Shell Dependency가 포함된 프로젝트를 다운받는다.
혹은 기본 Spring Boot 프로젝트에서 pom.xml에 아래의 Dependency 정보를 추가해도 된다.
* Spring Shell Dependency 
```
    <dependency>
        <groupId>org.springframework.shell</groupId>
        <artifactId>spring-shell-starter</artifactId>
        <version>2.0.0.RELEASE</version>
    </dependency>
```

<hr/>
* 만약 테스트 코드를 작성하지 않을거라면 start.spring.io에서 프로젝트를 생성한 경우 
자동으로 테스트 관련 dependency가 삽입되는데 pom.xml에서 아래 테스트 관련 dependency와 
src > test 패키지를 삭제하고 메이븐을 빌드하면 된다.


```
   <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-test</artifactId>
       <scope>test</scope>
   </dependency>
```

메이븐을 빌드할 때 명령어는 `mvn clean install` 을 터미널에서 입력하거나 IDE에서 직접 인스톨을 해도 상관없다.
빌드를 하면 target > 패키지명-0.0.1-SNAPSHOT.jar 이렇게 jar파일이 생성되고
이를 실행할 때는 `java -jar target/패키지명-0.0.1-SNAPSHOT.jar` 명령어로 실행할 수 있다.

<hr/>

이제 본격적으로 명령어를 추가해보자.
먼저 클래스를 하나 만들고 클래스에 @ShellComponent annotation을 달아준다.
그리고 명령어 메소드를 하나 만드는데 메소드에는 @ShellMethod annotation을 달아주고 명령어에 대한 설명을 입력해준다.


![CommandTest1](https://github.com/mewoo/SpringBootShell/blob/master/image/command_test_1.png?raw=true)


명령어를 작성한 뒤 메이븐 빌드 후 실행을 하면 shell 명령어를 입력받을 수 있게된다.
help를 입력하면 

![CommandTest2](https://github.com/mewoo/SpringBootShell/blob/master/image/command_test_2.png?raw=true)

메소드명과 annotation과 함께 달았던 설명이 나오고 
shell:> test 1 2 
이렇게 입력하면 3이라는 결과가 출력되는 것을 확인할 수 있다.