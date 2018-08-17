## Azure Function Proxy

항상 이게 뭔지 궁금했으나.. 배울려고 하지 않았다. 
이번에 OpenHack Event 참가준비하면서 알게 되었는데
왜 있자나 우리가 API만들다 보면 테스트 케이스도 만들고 그래야 하는데 이럴때 아주 유용한 서비스이다.
Azure Function Proxy를 사용하면 내 Function 으로 API 요청 들어온 경우 
-> 특정 URL에 대해서 내가 원하는데로 응답이 가능하게끔 아주 쉽게 설정할 수 있다. 

예를들어, 원래는 내 API에 적절한 URL과 적절한 Parameter를 넣어야지만 올바른 응답이 나올테지만
테스트 목적으로 특정 주소로 요청하면 -> 항상 특정 응답을 준다던지 할떄 아주아주 유용한 기능이다.

이 귀여운 몬트리올사는 아저씨가 아주 친절하게 설명해주셨다.
싸...사랑합니다...?
[https://www.youtube.com/watch?v=NyysLRSJUmk](https://www.youtube.com/watch?v=NyysLRSJUmk)