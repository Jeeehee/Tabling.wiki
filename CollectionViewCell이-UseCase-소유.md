## 문제
CollectionViewCell에 이미지 캐시처리를 하고 넣는 로직을 위해, 아래 이미지와 같은 로직으로 Cell이 `FetchImageUseCase`를 갖고 있었습니다.

<img width="1000" alt="이미지 제목" src="https://user-images.githubusercontent.com/92635121/211192292-a7bd86c3-1007-4efe-8c03-c7bf066e90c8.png">

View가 UseCase를 갖고있는게 어색하다고 느껴졌습니다.

<br>

## 해결
ListItemViewModel에 UseCase 변수를 선언 및 ViewModel만 주입한 후 이미지가 필요할 때, 해당 변수에 접근해 사용하는 로직으로 변경하였습니다.
