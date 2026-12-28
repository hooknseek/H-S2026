# 분석 도구와 자동화

LLM 에이전트를 활용한 모바일 앱 취약점 분석 도구를 정리한다.

| 문서 | 내용 |
| --- | --- |
| [MobHunt-구조와-파이프라인.md](MobHunt-구조와-파이프라인.md) | MobHunt의 목적과 구조, SCOPE → ACQUIRE → RECON → HUNT → CHAIN → VALIDATE → REPORT 단계별 입력·작업·출력, 검증 게이트 |
| [ARFSM-개요.md](ARFSM-개요.md) | ARFSM(Android Runtime Feature Security Mapper) 소개. 상세 내용은 별도 저장소에서 관리한다. |

## 두 도구의 비교

| 구분 | MobHunt | ARFSM |
| --- | --- | --- |
| 분석 방식 | 정적 분석 중심 | 동적 탐색과 런타임 계측 |
| 입력 | APK (디컴파일 결과) | 실행 중인 앱 (에뮬레이터·기기) |
| 핵심 질문 | 코드에 공격 가능한 경로가 있는가 | 사용자 행동이 어떤 내부 동작과 통신을 일으키는가 |
| 결과물 | 검증된 finding 후보와 보고서 초안 | 기능 목록과 검증 가설 |
| 공통점 | LLM의 출력은 가설이며, 최종 검증과 판단은 사람이 한다. | |

## 원본

- MobHunt: <https://github.com/ivRodriguezCA/MobHunt>
- ARFSM: <https://github.com/sua-h-lee/android-runtime-feature-security-mapper>
