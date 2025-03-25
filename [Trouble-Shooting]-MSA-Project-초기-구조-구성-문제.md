## ⚠️ 문제 상황

모노 레포 + 멀티 모듈 프로젝트 구조에서,
공통 모듈을 적용하여 다른 모듈에서 사용할 수 있도록 구성하는 상황인데,
build.gradle 설정 + settings.gradle 설정에 어려움을 겪는 중이었다.

특히, 정리한 공통 모듈이 타 모듈에 적용되지 않는 문제가 지속적으로 발생했다.


## ❗ 해결 방안

build.gradle 파일과 settings.gradle 파일에 추가해야 하는 설정이 있었다.

크게, 루트 경로에 build.gradle + settings.gradle 파일이 있고,
각 모듈 안에는 settings.gradle 파일 없이 build.gradle 파일만 존재하도록 구조를 수정해야 한다.

먼저 각 모듈 내부의 settings.gradle 파일을 수정한다.

그리고 루트 경로의 build.gradle과 settings.gradle 내용을 추가한다.

### 1. 루트 경로의 build.gradle

```gradle
subprojects {
    // 모든 하위 모듈에 적용할 설정
    //...
}
```

모든 하위 모듈에 적용할 설정을 `subprojects{}` 안에 담아준다.

그리고 하단에 

```gradle
// 공통 모듈
project(':common') {
    bootJar { enabled = false }
    jar { enabled = true }
}

// 타 모듈
project(':{모듈명}') {
    dependencies {
        implementation project(':common')
    }
}

// 각 모듈 의존성
// ...
```

공통 모듈 및 타 모듈의 내용을 정의한다.
공통 모듈은 bootJar 패키징이 필요 없으므로 그 설정을 추가하고,
각 모듈마다 공통 모듈을 받아가 사용할 것이므로 의존성을 추가한다.


### 2. 루트 경로의 settings.gradle
루트 프로젝트 하위에 있는 모듈을 전부 추가해준다.
```gradle
rootProject.name = '{프로젝트명}'

include 'common'
// .. 등등
```

### 3. 각 모듈의 build.gradle

마지막으로 각 모듈의 build.gradle 파일에 내용을 추가한다.

```gradle
dependencies {
	// 공통 모듈 추가
    implementation project(':common')
    
    // 기타 의존성 ..
}
```
