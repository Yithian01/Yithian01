<a href="https://github.com/Yithian01?tab=repositories"><img src="./embers.gif" width="100%" alt="Yithian01 · Game Server Developer — 모닥불 옆에서 쉬는 기사. 클릭하면 저장소 목록이 열립니다."></a>

<p align="center">
  <b>한 명이 움직이면, 다른 플레이어의 화면에도 그 움직임이 보이도록.</b><br>
  C++과 WinSock으로 멀티플레이 게임 서버를 만들고 있습니다.
</p>

<p align="center">
  <a href="https://github.com/Yithian01?tab=repositories"><b>◆ &nbsp;저장소 둘러보기</b></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Yithian01?tab=repositories&amp;language=c%2B%2B">C++ 프로젝트</a>
</p>

## Ⅰ　여정의 기록

**첫 번째 불씨　·　TCP 채팅**  
여러 클라이언트의 연결을 `select()`로 관리하고, FlatBuffers로 만든 메시지 앞에 길이를 붙여 패킷의 경계를 구분했습니다.

**두 번째 불씨　·　같은 세계에 접속하기**  
채팅 서버에 플레이어의 입장과 퇴장, 이동 이벤트를 추가했습니다. SDL 클라이언트는 서버에서 받은 좌표에 다른 플레이어를 그립니다.

<details>
<summary><b>다음 퀘스트　·　로그인한 유저와 게임 세션 연결하기</b></summary>

.NET 서버에서 로그인을 마친 플레이어가 TCP 서버에 접속할 때, 두 서버는 어떻게 같은 플레이어임을 확인할 수 있을까? 인증 정보와 게임 세션을 어디서 관리할지 설계하고 있습니다.

</details>

## Ⅱ　장비 목록

| 슬롯 | 장비 |
| :--- | :--- |
| 주 언어 | `C++`　`C#` |
| 네트워크 | `WinSock2`　`TCP/IP`　`FlatBuffers` |
| 서버와 데이터 | `.NET`　`SQLite` |
| 클라이언트 | `SDL` |

<details>
<summary>낡은 가방을 열어 본다</summary>

**진진의 비상식량 🍖🍖**  
모닥불에서 휴식했습니다. 다음 빌드를 시작합니다.

</details>
