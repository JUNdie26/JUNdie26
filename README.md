# 👋 Hyeonjong Jang (장현종)

> 🎓 가천대학교 스마트보안학과 2학년 (Gachon Univ., Dept. of Smart Security)
> 🛡️ 보안 동아리 **pay1oad** / CTF 다수 참여
> 📧 jhj00664@gmail.com
> 🧑‍💻 [github.com/JUNdie26](https://github.com/JUNdie26)

---

## About

메모리 안전성 취약점과 **퍼징 인프라**에 관심 있는 학부생입니다.
"툴을 돌려봤다"가 아니라 **왜 그 하네스가 그 코드 경로에 도달하는지**를 설명할 수 있는 연구를 지향합니다.

현재 관심 분야:
- 프로토콜 상태 기계(state machine)를 고려한 커버리지 기반 퍼징
- 파서 경계 검증(parser boundary validation) 감사
- 자원 고갈형(DoS) 결함 — sanitizer가 잡지 못하는 클래스

---

## 🔬 Research & Projects

### tinydtls state-based fuzzing (2026 ~ , 진행 중)
📦 [github.com/JUNdie26/tinydtls-state-fuzzing](https://github.com/JUNdie26/tinydtls-state-fuzzing)

Eclipse tinydtls (DTLS 1.2 구현) 대상 재현 가능한 퍼징 파이프라인.

- **하네스**: `dtls_handle_message()` 진입점에 AFL++ persistent mode 하네스 작성, ASAN 계측 `libtinydtls.a`와 링크
- **시드**: `dtls-client` 예제에서 실제 ClientHello(115 B)를 UDP로 캡처해 코퍼스 구성 — protocol version `0xfeff` 구조를 문서상 추정이 아니라 실측으로 확인
- **프로토콜 분석**: record layer(`is_record`) → handshake framing(`handle_handshake`) → state 전이 순으로 게이트를 문서화. 예: Gate C의 `fragment_length + 12 == data_length` 검사가 fragmentation 경로를 사실상 제거하는 점을 확인하고, 이를 퍼징 제약 조건으로 반영
- **베이스라인**: 250 exec/sec, 34 paths, 0 crashes — stateless 하네스(반복마다 context 초기화)의 한계로 커버리지가 epoch-0 ClientHello 경로에 갇힌다는 점을 수치로 명시
- **진행 중**: 핸드셰이크를 스크립팅해 `WAIT_CLIENTKEYEXCHANGE` / `WAIT_CHANGECIPHERSPEC` 등 중간 상태에서 퍼징을 시작하는 stateful 하네스

**Finding F1 — unbounded handshake reorder queue (DoS)**

POSIX 빌드의 handshake reorder queue에 상한이 없습니다. `NETQ_MAXCNT`는 Contiki/RIOT 등 임베디드 플랫폼 변형에만 존재하고, POSIX 경로의 `netq` 할당은 무제한 `malloc`으로 이어집니다. 순서가 어긋난 메시지를 계속 보내면 메모리 증가와 큐 삽입의 O(n²) 비용이 동시에 발생합니다.

> 이 결함은 **ASAN으로 탐지되지 않습니다** — 메모리 손상이 아니라 정상적인 할당의 누적이기 때문입니다. 탐지하려면 메모리 상한이나 타임아웃 계측이 필요합니다. 라이브 재현은 stateful 하네스 완성 후의 과제로 남겨두었습니다.

---

### Fuzzing / audit rigs (학습 및 방법론 연습)

| 대상 | 구성 | 상태 |
|---|---|---|
| `stb_vorbis` | AFL++ + ASAN, Ogg Vorbis 디코더 | 실행 중 |
| Redis | AFL++ + ASAN `redis-server` 빌드 | 빌드 완료 |
| cJSON / URL 파서 | 수동 로직 버그 감사 + URL 정규화 differential (SSRF 가정) | 감사 완료 — 가드 통과, 신규 결함 없음 |
| `cmp` (MessagePack) | 수동 파서 경계 감사 | 감사 완료 — 결함 없음 |

> **결과를 있는 그대로 적습니다.** 위 대상 중 신규 CVE는 아직 없습니다. 다만 각 리그에서 빌드 함정(예: Redis에서 LTO를 켜면 AFL++ 계측이 깨지는 문제)과 "이 코드는 왜 안 터지는가"에 대한 근거를 남겼고, 그 감사 기록 자체를 결과물로 취급합니다.

---

## 🔒 Technical Skills

- **Fuzzing**: AFL++ (persistent mode, ASAN 계측, 다중 인스턴스 병렬 실행, systemd 지속화)
- **Analysis**: 프로토콜 파서 감사, 상태 기계 분석, 경계 검증 리뷰
- **Languages**: C, Python, Bash
- **Systems**: Linux, autotools/Make 빌드 체인, Git

---

## 🎯 Goals

대학원에서 **퍼징 방법론** — 특히 상태 기반 프로토콜 퍼징과, sanitizer가 놓치는 결함 클래스(자원 고갈, 논리 버그)의 자동 탐지를 연구하고 싶습니다.

---

## 🌐 Contact

- 📧 [jhj00664@gmail.com](mailto:jhj00664@gmail.com)
- 🧑‍💻 [github.com/JUNdie26](https://github.com/JUNdie26)
