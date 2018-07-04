1. Gradle 설치 
<https://gradle.org/install/> 에서 다운받는다.
zip을 적당한 경로에 푼다.

2. 환경변수 설정

$ vi ~/.bash_profile
```

export JAVA_HOME=jdk설치경로/contents/Home
export GRADLE_HOME=gradle 설치 경로
export PATH=${PATH}:$JAVA_HOME/bin:$GRADLE_HOME/bin
```
저장 후 닫기
$ source ~/.bash_profile

$ echo $GRADLE_HOME 했을 때 bash_profile에 입력한 경로가 나와야 한다.

그리고 gradle 설치경로 /bin에서 

$ gradle -v 를 입력하면 버전정보가 출력 되어야한다.



3. build.gradle 속성 공부하기

// 의존성 설정에 사용할 프로퍼티

```
ext { 
 springBootVersion = 1.5.2
}
```

// build시 exclude에 입력된 부분을 제외하고 빌드

```
sourceSets {
	main {
		java {
			exclude '**/convert/*'
    	     }
	}
}
```

// MAVEN 의존성 추가
```
dependencies {
~~
}
```

// 프로젝트의 클래스와 리소스를 포함하는 JAR 파일을 생성
```
jar {
    archiveName = "${project.name}.jar"
}
```