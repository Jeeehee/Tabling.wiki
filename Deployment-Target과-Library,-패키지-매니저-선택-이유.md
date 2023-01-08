## Deployment Target 설정 이유
2022/05/31 기준 AppStore Support에 따르면,유저의 82%가 iOS 15 이상을, 14% 가 iOS 14를 사용하고 있다고 합니다.  
이하 버전은 4%에 불과해, Target을 iOS 14+ 로 지정하였습니다.

<br>

## Library - SwiftLint 사용 이유
해당 App의 코드는 타인이 읽을 때를 고려해, 최대한 불편함이 없도록 일관성 있게 작성하고 싶었습니다.  
SwiftLint로 코딩 컨벤션을 지정해, 코드를 읽을 때 도움이 되게 하였습니다.

<br>

## 패키지 매니저 - CocoaPods 선택 이유
[참고 링크](https://github.com/realm/SwiftLint/issues/3856#issuecomment-1040344855)  

위의 참고 링크에서 확인하실 수 있듯, SPM은 패키지 매니저이지만 커멘드라인 사용법을 실행에 옮길 수는 없습니다.  
따라서, SwiftLint를 만든 저자 중 한 명이 SPM 설치 방법이 없는 이유를 설명했습니다.

다른 방법으로는 `CocoaPods`, `Homebrew`, `Mint` 가 있습니다.  
Homebrew와 Mint 는 비슷한 성격의 툴이나, Homebrew가 더 대중적이며 많은 라이브러리들도 Homebrew의 설치 방법을 지원하고 있습니다.   
다만, Homebrew는 로컬 컴퓨터에 설치를 해야하는데 이때 개개인의 로컬 환경이 다를 수 있어 버전 등의 문제로 예기치 못한 에러가 발생할 수 있습니다.   
때문에 라이브러리의 버전을 통일하고 통합 관리를 하기로 위해 CocoaPods 을 선택하였습니다.
