## Diffie-Hellman Key Exchange
### 설명 잘 된 영상
[Secret Key Exchange (Diffie-Hellman) - Computerphile](https://www.youtube.com/watch?v=NmM9HA2MQGI)

## Virgil Security
[Virgil Security](https://virgilsecurity.com/)

- Diffie-Hellman Key Exchange를 구현한 security platform 서비스
- Hackatalk-server에서 이 Virgil Security를 사용 할 것임

## [김성현(seonghyeonkimm)](https://github.com/seonghyeonkimm)님 meetup 발표내용
### Virgil Token Management
1. 초기 Register 했을 경우
1. 다른 Device에서 다시 로그인했을 경우 (with backup PrivateKey)
1. 다른 Device에서 다시 로그인했을 경우 (without backup PrivateKey)

로그아웃, 로그인 하는 경우가 다른 Device에서 로그인하는 경우랑 똑같다고 생각해서 따로 구분하진 않았어요.
간단히 말로만 정리하자면, 다음과 같습니다.
1. register할 때 무조건 backup PrivateKey를 해두어야 Multi-Device, Logout하고 login을 했을 때에 이전 메시지들을 읽을 수 있도록 지원할 수 있다.
1. backup privateKey가 없다면 rotatePrivateKey를 해서 새로운 pulicKey, privateKey를 만들어 내고, 그렇게 되면 이전에 작성했던 message는 더 이상 decrypt할 수 없다.