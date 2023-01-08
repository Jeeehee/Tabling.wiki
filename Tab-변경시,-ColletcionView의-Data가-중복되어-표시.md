## 문제
아래 gif와 같이, 탭 변경시 하단의 CollectionView Cell의 Data가 겹쳐 보이는 문제가 발생했습니다.  

<img width="260" alt="이미지 제목" src="https://user-images.githubusercontent.com/92635121/211184712-3287d2c4-5b10-40ee-a421-69465d2a3e59.gif">


## 해결
CollectionView와 Cell을 재사용하여 생긴 문제였습니다.  
Cell의 Data 변경시 기존에 Cell에 그려져있던 UI가 지워지지 않았고, 때문에 여러 Data가 겹쳐 보이게 된 것이었습니다.

`override func prepareForReuse()` 메서드를 통해 Cell이 재사용되기 전에 Cell의 초기화를 진행해주었고, 아래와 같이 해당 문제가 해결된 것을 확인하였습니다.

<img width="260" alt="이미지 제목" src="https://user-images.githubusercontent.com/92635121/211185023-24a37078-0622-40e2-a691-7ab02df512a2.gif">
