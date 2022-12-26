# 자동 생성된 Wireguard profile로 VPN 접속하기

> Wireguard profile을 자동 생성하는 방법은 문서(TBD) 참고.
> 이 문서의 독자는 위 문서 방법대로 자동 생성된 <filename>.conf 파일을 소유하고있다고 가정함.

<details>
<summary>profile 파일 예시</summary>
<br>
```ini
[Interface]
Address = 10.222.0.195/24
PrivateKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

[Peer]
PublicKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
PresharedKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
AllowedIPs = 10.222.0.65/32
Endpoint = XXXXXXXXXXXXXXXXX:51902
PersistentKeepalive = 25

[Peer]
PublicKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
PresharedKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
AllowedIPs = 10.222.0.66/32
Endpoint = XXXXXXXXXXXXXXXXX:51902
PersistentKeepalive = 25

[Peer]
PublicKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
PresharedKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
AllowedIPs = 10.222.0.67/32
Endpoint = XXXXXXXXXXXXXXXXX:51902
PersistentKeepalive = 25
```
</details>


## Wireguard 설치

먼저 VPN에 접속할 기기에 Wireguard client를 설치해야한다.

### Linux

Distro마다, Desktop environment마다 설치해야할게 다르다. Linux 유저라면 [command-not-found](https://command-not-found.com/wg-quick)와 [Arch wiki](https://wiki.archlinux.org/title/WireGuard#Persistent_configuration)를 참고해서 알아서 설치하자.

### MacOS

[App Store](https://apps.apple.com/us/app/wireguard/id1451685025?mt=12)에서 Wireguard 설치


## profile 불러오기

client를 설치했다면 생성된 profile을 등록해서 연결할 수 있는 상태로 만들어야한다.

### Linux

Network daemon마다 다르다. Linux 유저라면 [command-not-found](https://command-not-found.com/wg-quick)와 [Arch wiki](https://wiki.archlinux.org/title/WireGuard#Persistent_configuration)를 참고해서 알아서 설정하자.

### MacOS

[https://serversideup.net/how-to-configure-a-wireguard-macos-client/](https://serversideup.net/how-to-configure-a-wireguard-macos-client/) 참고


## 연결 테스트

환경마다 다르지만 profile를 불러왔고 연결했다면 ping으로 테스트해볼 수 있다.
IP자리에는 profile 내용 중 Peer 아무거나 입력하면 된다.

`ping 10.222.0.65  # 맨 위 profile 예시`
