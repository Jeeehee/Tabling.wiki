## 고민
주로 코드로 UI를 구현해왔고, ViewController에 ViewModel을 주입하는데 어려움이 없었습니다.  
해당 프로젝트에선 스토리보드를 이용해 UI를 구현해야했기에, `ViewController 초기화 진행시 어떻게 ViewModel을 주입해 줄 것인가?` 하는 고민이 들었습니다.

## 해결
Apple에서는 iOS 13 이상부터 스토리보드에 원하는 ViewController를 만들고, custom initialization code를 통해 초기화를 진행할 수 있게 하는
`instantiateViewController(identifier:creator:)` 메서드를 제공해 주고 있습니다.  

이번 프로젝트에서 제가 설정한 MinimumTarget은 iOS14+ 이므로 해당 메서드를 사용해 해결하였습니다.

`instantiateViewController(identifier:creator:)` 메서드의 creator라는 closure를 사용해 coder를 받아 ViewController를 초기화하고 반환합니다.   
따라서, 아래와 같이 해당 메서드를 통해 ViewModel을 주입해주었습니다.

```swift
// 1. 사용할 스토리보드를 지정해줍니다.
let storyboard = UIStoryboard(name: "StoryboardName", bundle: nil)

// 2. instantiateViewController 를 사용해 ViewController를 생성 및 ViewModel을 주입해주었습니다.
storyboard.instantiateViewController(identifier: "Storyboard ID") { coder -> SaveViewController? in
    return .init(coder: coder, viewModel: viewModel) ?? SaveViewController(coder: coder, viewModel: viewModel)
}

```

[해당 공식 문서 바로가기 >](https://developer.apple.com/documentation/uikit/uistoryboard/3213989-instantiateviewcontroller)