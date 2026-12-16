<p align="center">
  <img src="./yithian/shop.gif" width="100%" alt="Yithian01의 잡화점 · 밝게 웃는 갈색 머리 상인과 잠든 고양이, 흔들리는 등불과 빛나는 수정">
</p>

<h2 align="center">안녕하세요, 게임 개발자 Yithian01입니다.</h2>

<p align="center">
  Unreal Engine에서 C++과 블루프린트로 게임을 만듭니다.
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./yithian/type/about-dark.svg">
  <img src="./yithian/type/about-light.svg" alt="About Me" width="300">
</picture>

플레이어가 장비 하나를 바꾸면 화면에 표시되는 능력치와 서버에 저장된 정보는 어떻게 달라질까요? 저는 이렇게 **클라이언트와 서버, 데이터베이스 사이에서 게임 데이터가 흐르는 과정**에 관심이 있습니다.

블루프린트로 만든 기능을 C++로 옮기고 두 환경을 연동합니다. 클라이언트와 서버 간 통신을 구현하고, 서버에서 데이터베이스에 게임 기록을 저장하고 조회합니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./yithian/type/stack-dark.svg">
  <img src="./yithian/type/stack-light.svg" alt="Tech Stack" width="300">
</picture>

| 분류 | 기술 스택 |
| :--- | :--- |
| **주 언어** | <img height="25" alt="C++" src="https://img.shields.io/badge/C%2B%2B-215D94?style=flat-square&amp;logo=cplusplus&amp;logoColor=white"> <img height="25" alt="C#" src="https://img.shields.io/badge/C%23-713C8A?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTMgM0gxMlY2SDZWMThIMTJWMjFIM1pNMTUgNUgxN1Y5SDE5VjVIMjFWOUgyNFYxMUgyMVYxNEgyNFYxNkgyMVYyMEgxOVYxNkgxN1YyMEgxNVYxNkgxMlYxNEgxNVYxMUgxMlY5SDE1Wk0xNyAxMVYxNEgxOVYxMVoiLz48L3N2Zz4%3D"> |
| **엔진** | <img height="25" alt="Unreal Engine" src="https://img.shields.io/badge/Unreal%20Engine-333B4B?style=flat-square&amp;logo=unrealengine&amp;logoColor=white"> <img height="25" alt="Blueprints (BP)" src="https://img.shields.io/badge/Blueprints%20(BP)-245887?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTEgMkgxMVYxMEg3VjE0SDE3VjEySDIzVjIySDEzVjE2SDVWMTBIMVoiLz48L3N2Zz4%3D"> |
| **네트워크** | <img height="25" alt="WinSock2" src="https://img.shields.io/badge/WinSock2-205775?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTEgNEwxMSAzVjExSDFaTTEzIDNMMjMgMVYxMUgxM1pNMSAxM0gxMVYyMUwxIDIwWk0xMyAxM0gyM1YyM0wxMyAyMVoiLz48L3N2Zz4%3D"> <img height="25" alt="TCP/IP" src="https://img.shields.io/badge/TCP%2FIP-14645F?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTggMUgxNlY4SDEzVjExSDIxVjE2SDI0VjIzSDE2VjE2SDE5VjEzSDVWMTZIOFYyM0gwVjE2SDNWMTFIMTFWOEg4WiIvPjwvc3ZnPg%3D%3D"> <img height="25" alt="FlatBuffers" src="https://img.shields.io/badge/FlatBuffers-844920?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTAgN0wxMiAxTDI0IDdMMTIgMTNaTTAgMTJMMyAxMC41TDEyIDE1TDIxIDEwLjVMMjQgMTJMMTIgMThaTTAgMTdMMyAxNS41TDEyIDIwTDIxIDE1LjVMMjQgMTdMMTIgMjNaIi8%2BPC9zdmc%2B"> |
| **서버와 데이터** | <img height="25" alt=".NET" src="https://img.shields.io/badge/.NET-55399E?style=flat-square&amp;logo=dotnet&amp;logoColor=white"> <img height="25" alt="SQLite" src="https://img.shields.io/badge/SQLite-225477?style=flat-square&amp;logo=sqlite&amp;logoColor=white"> |
| **클라이언트** | <img height="25" alt="SDL" src="https://img.shields.io/badge/SDL-38604D?style=flat-square&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTEgM0gyM1YxOEgxNFYyMEgxOVYyMkg1VjIwSDEwVjE4SDFaTTQgNlYxNUgyMFY2WiIvPjwvc3ZnPg%3D%3D"> |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./yithian/type/next-dark.svg">
  <img src="./yithian/type/next-light.svg" alt="Next Steps" width="300">
</picture>

**Graphics**  
정점(Vertex)이 화면에 표시되기까지의 렌더링 파이프라인과 더블 버퍼링(Double Buffering)의 동작 원리를 이해하고 싶습니다.

**Game Engines**  
Unity와 Godot에서도 같은 게임 시스템을 구현해 보고, Unreal Engine과 비교해 각 엔진이 객체와 동작을 어떻게 구성하는지 살펴보고 싶습니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./yithian/type/blog-dark.svg">
  <img src="./yithian/type/blog-light.svg" alt="Personal Blog" width="300">
</picture>

[**AlgoDew Valley**](https://jinjin76.tistory.com/)
