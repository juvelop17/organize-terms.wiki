### **Gradle**

Gradle은 소프트웨어 개발 프로젝트에서 빌드, 테스트, 배포 과정을 자동화하는 빌드 도구이다. 주로 Java, Kotlin, Android, Groovy, Scala 등 다양한 언어와 플랫폼을 지원한다.

---

#### **특징**
1. **DSL(Domain-Specific Language)를 사용한다.**
   - Groovy 또는 Kotlin DSL로 빌드 스크립트를 작성한다.
   - 가독성이 높고 유연하게 설정할 수 있다.

2. **의존성 관리를 제공한다.**
   - 프로젝트에서 사용하는 외부 라이브러리와 플러그인을 쉽게 추가하고 관리할 수 있다.
   - Maven 중앙 저장소, JCenter 등을 지원한다.

3. **태스크 기반의 시스템이다.**
   - 빌드 과정을 태스크(Task) 단위로 나누어 처리한다.
   - 태스크 간의 의존성을 설정하여 효율적으로 빌드를 수행한다.

4. **병렬 빌드를 지원한다.**
   - 여러 작업을 병렬로 처리하여 대규모 프로젝트에서도 빠른 빌드를 가능하게 한다.

5. **Android의 공식 빌드 도구이다.**
   - Android Studio에서 기본적으로 사용된다.

---

#### **주요 구성 요소**
1. **프로젝트(Project)**  
   Gradle에서는 하나의 프로젝트를 빌드 단위로 관리한다. 단일 모듈 또는 멀티 모듈 프로젝트로 구성할 수 있다.

2. **태스크(Task)**  
   빌드 작업의 기본 단위이다. 컴파일, 테스트, 패키징, 배포 등의 작업을 태스크로 수행한다.

3. **빌드 스크립트(Build Script)**  
   프로젝트의 빌드 및 의존성을 설정하는 파일이다. 주요 파일로는 `build.gradle` (Groovy) 또는 `build.gradle.kts` (Kotlin) 파일이 있다.

---

#### **예제**
**기본 `build.gradle` 파일 (Java 프로젝트):**
```groovy
plugins {
    id 'java'
}

group 'com.example'
version '1.0.0'

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.apache.commons:commons-lang3:3.12.0'
    testImplementation 'junit:junit:4.13.2'
}
```

**명령어 예제:**
1. `gradle build`  
   프로젝트를 빌드한다.

2. `gradle dependencies`  
   프로젝트 의존성을 확인한다.

3. `gradle tasks`  
   실행 가능한 태스크 목록을 확인한다.

---
