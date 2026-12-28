# 원데이 취약점 사례

공개된 메신저 앱 1-day 취약점 사례를 같은 형식(대상·식별자·분류·요약·배경·공격 흐름·근본 원인·영향·패치·출처)으로 정리한다.

전체 문서: [메신저-앱-원데이-취약점-사례.md](메신저-앱-원데이-취약점-사례.md)

## 사례 목록

| # | 대상 | 식별자 | 유형 | 요약 |
| --- | --- | --- | --- | --- |
| 1 | Slack Android | HackerOne #200427 | Intent Redirection | exported Activity가 중첩 Intent를 실행해 내부 Activity 접근 |
| 2 | Signal Android | GHSL-2026-102 | Intent Redirection | 업데이트 리시버를 통해 복호화된 첨부파일 유출 |
| 3 | Signal Android | GHSL-2026-082 | 인가 누락 | 한 그룹의 관리자 권한으로 다른 대화방 메시지 삭제 |
| 4 | Telegram Android | CVE-2024-7014 | 입력 검증 | 악성 파일을 동영상으로 위장해 APK 설치 유도 (EvilVideo) |
| 5 | Signal Android | CVE-2019-17191 | 상태 머신 결함 | 받지 않은 통화가 연결되어 마이크 활성화 |
| 6 | WhatsApp iOS/macOS | CVE-2025-55177 | 인가 누락 + 체인 | 연결된 기기 동기화 메시지 위조 → 제로클릭 스파이웨어 |
| 7 | Signal Android | CVE-2025-5715 | 인증 우회 | 생체 인증 앱 잠금 우회 (물리 접근) |
| 8 | LINE Android | CVE-2026-16881 | 코드 인젝션 | 프로필 열람만으로 임의 코드 실행 |
| 9 | LINE Letter Sealing v2 | LINE-Break (2025) | 재전송 공격 | stateless 암호화 구조로 과거 암호문 재전송 가능 |
| 10 | WhatsApp | 학술 연구 (2025) | 요청 제한 미흡 | 연락처 조회 API로 대규모 사용자 열거 |
| 11 | Messenger Kids | Meta 버그바운티 | 인가 누락 | 임의 사용자를 아이 계정 연락처로 추가 |
| 12 | Facebook Messenger | Meta 버그바운티 (2019) | IDOR | 타인의 비공개 첨부파일 탈취 |
| 13 | Facebook Messenger 채팅 Rooms | Meta 버그바운티 (2018) | 인가 누락 | 일반 참가자가 참가 요청 거부 |

통화·시그널링 계층의 공개 발표 사례(WhatsApp RECON 2025, Zoom XMPP)는 [통신과-네이티브-기초/공개-발표-사례-분석.md](../통신과-네이티브-기초/공개-발표-사례-분석.md)에 정리했다.
