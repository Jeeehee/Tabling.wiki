## MVVM + CleanArchitecture 채택 이유

<img width="1000" alt="이미지 제목" src="https://user-images.githubusercontent.com/92635121/211208558-44ff3e43-4e8c-45c3-98d2-bce8dc08216c.png">

<br>
<br>

위 이미지와 같이 Layer와 Protocol로 관심사를 분리하고, 외부 3rd-party에 의존하지 않아 재사용성을 높일 수 있습니다.  
CleanArchitecture 사용시 특정 부분을 수정해야할 때, 어디를 변경하면 될지 빠르게 파악할 수 있습니다.  

전반적으로 객체를 분리하고 Protocol로 추상화 함에 따라, 각 역할들이 갖는 책임을 나눴습니다.  
각자의 역할만 수행하게해 불필요한 코드를 읽는 시간을 줄이고, 유지보수에 용이하며, 테스트 가능한, 읽기 쉬운 코드를 작성하기위해 사용하였습니다.