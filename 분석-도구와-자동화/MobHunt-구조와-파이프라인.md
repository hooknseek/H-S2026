# MobHunt 구조 분석

- 원본 저장소: <https://github.com/ivRodriguezCA/MobHunt>
- 소개 글: <https://ivrodriguez.com/introducing-mobhunt/>

> 이 문서는 원본 저장소의 공개 문서와 코드를 읽고 구조를 정리한 학습 자료다. 세부 동작은 버전에 따라 달라질 수 있으므로 원본 저장소를 함께 확인한다. 이 문서는 Android 분석 흐름을 중심으로 다루며 iOS 전용 스크립트는 제외했다.

## 1. 목적

MobHunt는 버그바운티 프로그램의 모바일 앱 취약점을 찾기 위한 **에이전트 기반 모바일 보안 연구 시스템**이다. 사람이 모바일 버그바운티에서 하던 일(범위 확인 → 앱 확보 → 공격 표면 정리 → 취약점 조사 → 검증 → 보고서 작성)을 여러 전문 AI 에이전트에게 나눠 맡기고, 발견한 후보 중 가치 없는 항목을 걸러 내 보고서 초안까지 만든다.

### 일반 스캐너와의 차이

일반 자동화 스캐너는 "인증서 피닝 없음", "exported Activity 존재", "API 키 문자열 존재" 같은 **설정·패턴을 관찰**하는 데서 멈춘다. 이런 사실 자체는 취약점이 아니다. MobHunt는 여기서 한 걸음 더 나아가 헌터 에이전트에게 다음 질문을 던진다.

> "그래서 공격자가 실제로 무엇을 할 수 있는가?"

헌터는 해당 설정이 실제 코드 경로에서 어떻게 쓰이는지, 어떤 값이 전달되는지, 민감 정보가 포함되는지를 추적한다. 구체적인 공격 경로가 확인되면 finding 후보로 기록하고, 확인되지 않으면 조사 내용과 함께 dead-end로 기록한다.

### 설계 원칙

| 원칙 | 내용 |
| --- | --- |
| 좁은 임무 | 에이전트 하나에 앱 전체를 맡기지 않는다. 하나의 취약점 클래스 또는 하나의 공격 표면만 맡긴다. (예: "`myapp-auth://` 스킴이 OAuth 콜백으로 쓰이는데, 다른 앱이 같은 스킴을 등록해 콜백을 가로챌 수 있는지 확인하라.") |
| 프롬프트 중심 제어 | 분석 방법과 판단 기준은 Python 코드가 아니라 에이전트·스킬·규칙을 정의한 Markdown 파일에 있다. |
| 도구는 손발 | Python·셸 스크립트는 jadx, apktool, Ghidra, Semgrep, Mariana Trench 같은 외부 도구를 실행하고 결과를 정규화할 뿐이다. 그 결과가 실제 취약점인지, 공격 가능한지, 심각도가 어느 정도인지는 에이전트가 판단한다. |
| 엄격한 검증 | "많이 찾기"보다 "가치 없는 결과 걸러 내기"를 중시한다. 확신이 없으면 버리고, 다음 반복에서 다시 판단한다. |
| 에이전트 루프 | 결과가 부족하면 아직 다루지 않은 영역으로 다시 탐색한다. |
| 사람의 최종 판단 | MobHunt는 연구 보조 도구이지 정답을 주는 도구가 아니다. 코드 확인, 공격 경로 확인, 재현, 영향 확인, PoC 확인, 제출 판단은 사람이 한다. |

### 반드시 지키는 규칙

1. **앱은 공식 출처에서만 확보한다.** Android는 Google Play 또는 직접 관리하는 에뮬레이터의 Aurora Store로 설치한 뒤 ADB로 APK를 추출한다. APKMirror·APKPure 같은 미러 사이트는 변조·재패키징되었거나 오래된 파일일 수 있어 사용하지 않는다.
2. **자격 증명을 외부 CLI 도구에 넘기지 않는다.** 비밀번호, 토큰, API 키를 명령줄 인자로 넘기면 다른 프로세스가 `argv`를 읽거나 셸 히스토리에 남을 수 있다. 환경 변수를 쓰고, 필요하면 프로젝트 내부에서 직접 구현한다.
3. **Python 의존성은 저장소 최상위 `.venv`에 설치한다.** Semgrep·Mariana Trench를 `PATH`에서 찾지 못하면 `<MobHunt>/.venv/bin/`에서 찾기 때문이다.

### 한계

- **정적 분석 중심**이다. 운영 중인 앱에 대한 동적 계측은 수행하지 않는다.
- 결과물은 확정된 취약점이 아니라 사람이 검증할 가치가 있는 후보와 보고서 초안이다.

---

## 2. 구조

MobHunt는 독립 실행 프로그램이 아니라 **Claude Code 프로젝트**다. 저장소 디렉터리에서 Claude Code를 실행하고 슬래시 명령으로 파이프라인을 실행한다.

### 구성 요소의 역할

| 구성 요소 | 역할 | 위치 |
| --- | --- | --- |
| Command | 무슨 일을 시킬 것인가 | `.claude/commands/` |
| Agent | 그 일을 누가 할 것인가 | `.claude/agents/` |
| Skill | 그 일을 하려면 무엇을 알아야 하는가 (필요할 때만 컨텍스트에 로드) | `.claude/skills/` |
| Rule | 무슨 일을 하든 지켜야 하는 규칙 (항상 로드) | `rules/` |
| Tool | 외부 분석 도구 실행과 결과 정규화 | `tools/` |

### 디렉터리 구조

```text
MobHunt/
├── .claude/
│   ├── agents/        # 서브 에이전트 정의
│   ├── commands/      # 슬래시 명령 정의
│   └── skills/        # 상황에 따라 로드되는 지식
├── config/            # 설정 예시 (config.example.json, providers.example.json)
├── docs/              # 설계 문서
├── rules/             # 상시 규칙, Semgrep 규칙(rules/semgrep/), Mariana Trench 설정(rules/mt/)
├── tools/
│   ├── acquisition/   # 앱 확보·추출
│   ├── analysis/      # 정찰·정적 분석 (android/, shared/)
│   ├── binary_analysis/
│   ├── orchestrator/  # 파이프라인 상태 관리
│   ├── validation/    # 자동 검증 게이트
│   └── reporting/     # CVSS 계산, 보고서 생성
├── wordlists/         # 시크릿 탐지, URL 스킴 패턴
│
├── workspace/         # [실행 시 생성] 확보한 앱, 디컴파일 결과, 분석 상태
├── recon/             # [실행 시 생성] 범위, 공격 표면 지도
├── findings/          # [실행 시 생성] raw / validated / killed finding
└── reports/           # [실행 시 생성] 보고서 초안
```

`workspace/`, `recon/`, `findings/`, `reports/`는 `.gitignore` 대상이다. 실제 분석 대상의 바이너리, 취약점, 시크릿이 들어가므로 커밋하거나 공개 문서에 복사하지 않는다.

### 상시 규칙

모든 에이전트는 다음 네 규칙을 항상 로드한 상태로 동작한다.

| 파일 | 내용 |
| --- | --- |
| `rules/ethics.md` | 책임 있는 보안 연구 규칙 |
| `rules/hunting.md` | 취약점 탐색 규칙 |
| `rules/reporting.md` | 보고서 작성 규칙 |
| `rules/mobile-specific.md` | 모바일 환경 전용 규칙 |

### 에이전트

기본 `balanced` 프로필 기준이다. 프로필(`quality` / `balanced` / `economy`)에 따라 모델, 토큰 한도, 동시 실행 수, 반복 횟수가 달라진다.

| 에이전트 | 모델 | 역할 |
| --- | --- | --- |
| orchestrator | Opus | 전체 파이프라인 조율, 에이전트 루프 제어 |
| scope-agent | Haiku | 버그바운티 프로그램에서 모바일 자산과 범위 추출 |
| acquisition-agent | Sonnet | 앱 다운로드, 추출, (iOS) 복호화 |
| android-hunter | Opus | Android 취약점 클래스별 탐색 (최대 5개 병렬) |
| android-mariana-hunter | Opus (1M context) | Mariana Trench taint 분석 결과 분류 |
| android-semgrep-hunter | Sonnet (1M context) | jadx 결과에 대한 Semgrep 결과 분류 |
| ios-hunter | Opus | iOS 취약점 탐색 (최대 5개 병렬) |
| ios-semgrep-hunter | Sonnet (1M context) | IPA 리소스·번들 소스에 대한 Semgrep 결과 분류 |
| chain-builder | Sonnet | 개별 finding을 공격 체인으로 결합 |
| validator | Sonnet | 검증 게이트 적용 |
| report-writer | Opus | 플랫폼 제출용 보고서 작성 |

모델 배정의 원칙:

- **Haiku**: 추론이 거의 필요 없는 구조화된 추출 (정책 페이지에서 패키지명·제외 조항 추출)
- **Sonnet**: 정해진 체크리스트를 일관되게 적용하는 검증·연결·분류
- **Sonnet 1M context**: 깊은 추론보다 대용량 결과를 한 번에 담는 능력이 중요한 SAST 결과 분류
- **Opus**: 코드 경로의 도달 가능성, 하드코딩된 키의 권한 판단처럼 깊은 추론이 필요한 탐색과 보고서 작성
- **Opus 1M context**: 앱 전체 호출 그래프를 다루는 taint 분석

### 헌터 그룹

| 그룹 | 구성 | 특징 |
| --- | --- | --- |
| Group A (취약점 클래스 전문가) | android-hunter × 최대 5 (components / intents / storage / network / native), ios-hunter × 최대 5 | 디컴파일 코드와 설정의 맥락을 보고, 공격자가 실제로 도달할 수 있는 경로인지 깊게 추론한다. |
| Group B (도구 연동 전문가) | android-mariana-hunter, android-semgrep-hunter, ios-semgrep-hunter | 대용량 도구 결과를 컨텍스트에 적재해 기계적으로 분류한다. |

Android 앱 하나를 분석할 때 최대 7개(Group A 5 + Group B 2)의 헌터가 동시에 실행된다. Group A의 android-hunter 다섯 인스턴스는 다음 영역을 하나씩 맡는다.

| 인스턴스 | 담당 영역 | 주로 보는 것 |
| --- | --- | --- |
| 1 | Component Exposure | exported Activity·Service·Receiver·Provider |
| 2 | Intent & Deep Links | Intent·딥링크·App Link 처리 |
| 3 | Data Storage | SharedPreferences, DB, ContentProvider |
| 4 | Network & WebView | 네트워크 보안 설정, 인증서 처리, WebView |
| 5 | Native & Secrets | 네이티브 라이브러리, 하드코딩된 시크릿, 암호 사용 |

오케스트레이터는 RECON 결과의 신호 강도에 따라 헌터 배정을 조정한다. 예를 들어 URL 스킴·딥링크가 많으면 Intent 헌터에 더 많은 목표를 주고, 네이티브 라이브러리가 없으면 Native 헌터를 생략하고, WebView가 없으면 Network & WebView 헌터를 축소한다.

### 명령

```text
/hunt <program_name_or_url> [--platform ios|android|both]
```

- `<program>`에는 APK·IPA 경로나 앱 이름이 아니라 **버그바운티 프로그램의 이름·핸들 또는 URL**을 넣는다. 이름을 넣으면 scope-agent가 검색으로 프로그램을 찾으므로 잘못 식별될 수 있어, 가능하면 URL이 더 정확하다.
- 공식 지원 플랫폼은 HackerOne, Bugcrowd, Intigriti다. 자체 사이트로 운영하는 프로그램도 URL을 넣을 수는 있지만, 추출된 `scope.json`을 사람이 반드시 확인해야 한다.

| 명령 | 설명 |
| --- | --- |
| `/hunt <program>` | 전체 파이프라인 실행 |
| `/scope <program>` | 프로그램에서 모바일 분석 대상 확인 |
| `/acquire <app>` | 앱 다운로드·추출·복호화 |
| `/recon <app>` | 정적 분석으로 공격 표면 조사 |
| `/hunt-android <app>` / `/hunt-ios <app>` | 플랫폼별 취약점 탐색 |
| `/chain` | finding을 공격 체인으로 연결 |
| `/validate` | finding 검증 |
| `/triage` | 2분 내외의 빠른 진행 여부 판단 |
| `/report` | 제출용 보고서 생성 |

---

## 3. 파이프라인

```text
/hunt <program>  →  SCOPE → ACQUIRE → RECON → HUNT → CHAIN → VALIDATE → REPORT
                                               ▲                          │
                                               └──── LOOP DECISION ───────┘
```

| 단계 | 담당 | 시간 예산 | 입력 | 하는 일 | 출력 |
| --- | --- | --- | --- | --- | --- |
| **SCOPE** | scope-agent (Haiku) | 2분 | 버그바운티 프로그램 이름 또는 URL | HackerOne/Bugcrowd API·프로그램 페이지를 읽어 모바일 자산(패키지명·Bundle ID), 허용·금지 테스트, 제외 조건을 추출하고 프로그램 가치를 평가한다. 오케스트레이터는 추천값을 그대로 따르지 않고 정책을 다시 확인해 진행 여부를 결정한다. | `recon/<target>/scope.json` (`recommendation: HUNT / SKIP / REVIEW` 포함) |
| **ACQUIRE** | acquisition-agent (Sonnet) | 5분 | `scope.json`의 패키지명 | 공식 경로로 설치한 앱에서 ADB로 APK(base·split)를 추출한다(`android_acquire.sh`). `extract_apk.py`가 apktool·jadx를 실행해 리소스·매니페스트와 Java 소스를 만든다. Hermes 매직 바이트(`c6 1f bc 03`)로 React Native 여부를 확인한다. | `workspace/<target>/android/extracted/{apktool,jadx,raw}/`, `structure.json`, `acquisition_report.json`, `analysis_mode`(full / partial) |
| **RECON** | 오케스트레이터가 도구를 직접 실행 (서브 에이전트 없음) | 10분 | 추출된 앱과 `analysis_mode` | 매니페스트·컴포넌트·intent filter·딥링크·ContentProvider·WebView·문자열·SharedPreferences·네트워크 보안 설정·DEX 클래스·시크릿·인증서 피닝·암호 API·API 엔드포인트·SDK를 분석한다. React Native면 Hermes 바이트코드, 네이티브 라이브러리가 있으면 Ghidra 분석을 추가한다. 이후 오케스트레이터가 결과 JSON을 모두 읽고 신호가 강한 공격 표면을 판단한다. | `recon/<target>/*.json` (공격 표면 지도) |
| **HUNT** | Group A + Group B 헌터 병렬 | 30분 | `recon/` 공격 표면 지도 | 각 헌터가 자기 담당 recon 결과를 읽고 jadx 소스를 직접 검토한다. Mariana Trench(source→sink taint)와 Semgrep(패턴) 결과를 분류한다. 헌터끼리 결과를 교차 참조해 중복이면 기존 finding에 근거를 추가한다. 찾지 못한 헌터는 무엇을 확인했고 왜 문제가 없다고 판단했는지 기록한다. | `findings/<target>/android/<vuln_class>/finding_NNN.json`, `dead_end.json`, `recon/<target>/sast/*/candidates.json` |
| **CHAIN** | chain-builder (Sonnet) | 10분 | `findings/`의 개별 finding | 전체 finding을 색인하고, 딥링크→WebView 같은 우선 패턴부터 알려진 체인 패턴과 대조해, 단독으로는 약한 문제들이 실제 공격 흐름으로 이어지는지 확인한다. | `findings/<target>/chains/chain_NNN.json` |
| **VALIDATE** | `validate.py`(자동) → validator (Sonnet) | 10분 (Quick Triage 2분) | finding과 chain | 1차로 `validate.py`가 `mobile_gates.py`의 고정 규칙(never-submit, 범위 정합성, 신뢰도, 플랫폼 조건)을 적용해 확정 KILL을 걸러 낸다. 2차로 validator가 Mobile 7-Question Gate와 4개 post-gate를 적용해 최종 판정한다. | `findings/<target>/validated/`, `killed/`, `needs_review/`, `validation_summary.json` |
| **REPORT** | report-writer (Opus) | finding당 10분 | 검증을 통과한 finding과 chain | `poc_generator.py` 출력을 참고하고, `cvss_mobile_calculator.py`로 CVSS 3.1 점수·벡터를 계산하고, `report_generator.py`로 플랫폼 템플릿(HackerOne / Bugcrowd / 일반)에 맞춰 영향 중심 제목과 재현 절차를 작성한다. | `reports/<target>/<finding_id>_report.md`, `.json` |
| **LOOP DECISION** | 오케스트레이터 (Opus) | — | 검증된 finding 수, 커버한 취약점 클래스, dead-end 기록, 반복 횟수, 비용 | 종료 조건을 확인한다. 종료하지 않으면 다루지 않은 취약점 클래스와 분석이 부족한 공격 표면을 찾아 새 헌터를 배치하고 HUNT로 돌아간다. 이미 확인한 영역은 dead-end 기록을 보고 다시 검사하지 않는다. | 최종 보고서 목록과 심각도 보고, 또는 HUNT 재실행 |

### RECON 단계에서 사용하는 분석 도구

모든 도구는 판단 없이 결과를 JSON으로 정규화해 `recon/<target>/`에 저장하며, 결과는 표의 오른쪽 열에 적힌 헌터가 주로 사용한다.

| 도구 | 하는 일 | 주 사용처 |
| --- | --- | --- |
| `manifest_analyzer.py` | application 플래그, 권한, SDK 버전, 커스텀 권한 보호 수준 등 매니페스트 오설정 점검 (아래 심각도 기준 참고) | 헌터 1 |
| `component_extractor.py` | Activity(·alias)·Service·Receiver·Provider의 실효 export 상태(명시값, intent-filter에 의한 암묵적 export), 권한 요구, intent filter 분석. 권한 없는 exported 컴포넌트는 HIGH, `grantUriPermissions=true`이면서 권한 없는 Provider는 CRITICAL로 표시 | 헌터 1 |
| `intent_filter_analyzer.py` | 딥링크 스킴·호스트·경로 추출, 웹 링크/커스텀 스킴/App Link(autoVerify) 분류, 커스텀 스킴 하이재킹 위험·autoVerify 없는 웹 링크·지나치게 넓은 경로 패턴·호스트 없는 스킴 점검, 진입점별 `adb shell am start` 테스트 명령 생성 | 헌터 2, chain-builder |
| `content_provider_scanner.py` | Provider의 export·권한·`path-permission` 점검, 소스의 SQL 문자열 결합(`rawQuery`, `execSQL`, selection 결합), `openFile` 재정의·`file://` URI 처리 패턴 탐지 | 헌터 3 |
| `webview_analyzer.py` | `setJavaScriptEnabled`, 파일 접근 설정(`setAllowUniversalAccessFromFileURLs` 등), `addJavascriptInterface`와 `@JavascriptInterface` 메서드, `shouldOverrideUrlLoading` 미구현, Intent 값이 들어가는 `loadUrl` 탐지 | 헌터 4, chain-builder |
| `string_extractor.py` | 소스·`strings.xml`·assets·`res/raw`의 클라우드 키, 토큰, 개인 키, 하드코딩된 비밀번호, URL, API 경로, 내부·개발용 URL 추출 (값은 마스킹) | 헌터 5 |
| `shared_prefs_analyzer.py` | `MODE_WORLD_READABLE`/`WRITEABLE` 같은 안전하지 않은 모드와, 키 이름으로 추정한 민감 데이터(token, password 등) 저장 탐지 | 헌터 3 |
| `network_security_config.py` | base-config·domain-config의 평문 허용, 사용자 CA 신뢰, pin-set, debug-overrides 분석 | 헌터 4 |
| `dex_class_analyzer.py` | 클래스를 network·crypto·auth·storage·webview·deep-link로 분류하고, `X509TrustManager`·`HostnameVerifier`·`WebViewClient` 등을 상속·구현한 클래스를 표시 | 오케스트레이터 우선순위 판단 |
| `secret_scanner.py` | 정규식 패턴 세트로 키·토큰·자격 증명 탐지 (커스텀 패턴 추가 가능) | 헌터 5 |
| `cert_pinning_detector.py` | OkHttp `CertificatePinner`, NSC pin-set, 커스텀 TrustManager 등 피닝 구현과 우회 지표(trust-all, `handler.proceed()` 등) 탐지 | 헌터 4 |
| `crypto_analyzer.py` | MD5·SHA1·DES·RC4·ECB 등 취약한 알고리즘, 하드코딩된 키·IV 탐지 | 헌터 5 |
| `api_endpoint_extractor.py` | URL, API 경로 추출과 도메인별 분류, 내부·사설 IP 표시 | 헌터 4 |
| `sdk_fingerprinter.py` | 패키지·클래스 이름으로 포함된 서드파티 SDK와 알려진 CVE 탐지 | 오케스트레이터, chain-builder |
| `hermes_extractor.py` | (React Native) Hermes 바이트코드 번들의 문자열 테이블 추출. RN 앱은 로직이 JS 번들에 있어 신호가 강한 경우가 많다 | 헌터 2·5 |
| `ghidra_analyze.sh` | (네이티브 라이브러리) Ghidra headless로 JNI export, 보안 관련 네이티브 함수(OpenSSL, `strcpy`, `system` 등), 문자열, 스택 카나리·FORTIFY 여부 분석 | 헌터 5 |

#### manifest_analyzer의 심각도 기준

| 심각도 | 조건 |
| --- | --- |
| CRITICAL | `debuggable=true` |
| HIGH | `usesCleartextTraffic=true`, targetSdk < 28(평문 기본 허용), targetSdk < 24(사용자 CA 기본 신뢰) |
| MEDIUM | `allowBackup=true`(미선언 시 기본 true), targetSdk < 31(intent-filter 컴포넌트 암묵적 export), 보호 수준이 normal/dangerous인 커스텀 권한 |
| LOW | Network Security Config 미정의, minSdk < 21 |
| INFO | dangerous 권한 요청 |

이 심각도는 도구가 붙이는 1차 표시일 뿐이다. 예를 들어 `debuggable`이나 `allowBackup`은 이후 never-submit 규칙에 걸려 단독으로는 제출 대상이 되지 않는다.

#### HUNT 단계의 SAST 러너

| 러너 | 동작 |
| --- | --- |
| `mariana_trench_runner.py` | Mariana Trench로 source→sink taint 분석을 실행하고, `rules/mt/`의 커스텀 규칙을 함께 적용한다. raw 결과는 보존하고 issue만 평탄화해 후보 목록으로 넘긴다. 심각도 판단은 하지 않는다. |
| `semgrep_android_runner.py` | jadx 결과에 MobHunt 규칙(`rules/semgrep/android`)과 커뮤니티 룰셋(`p/java`, `p/kotlin`)을 적용한다. `workspace/`가 gitignore 대상이라 `--no-git-ignore`가 필요하고, 분석 대상 정보가 외부로 나가지 않도록 `--metrics off`로 텔레메트리를 끈다. |

### 실행 상태 관리

- 오케스트레이터는 `workspace/<target>/hunt_state.json`을 정해진 스키마로 유지한다. 현재 phase, `loop_iteration`(기본 최대 3회), 헌터 배정 현황, finding 집계, dead-end, 비용 추적(토큰, 스폰한 에이전트 수)이 들어간다.
- `tools/orchestrator/hunt.py`는 판단하지 않는 "장부 담당" 스크립트다. 디렉터리 생성, RECON 도구 순차 실행, `validate.py` 호출, 상태 저장을 기계적으로 처리한다.
- `HuntPipeline.should_loop()`는 검증된 finding이 2개 이상이거나, 반복 횟수가 최대치에 도달했거나, 스폰한 에이전트 수가 비용 한도(기본 20)에 도달하면 종료로 판단한다. `get_uncovered_areas()`는 플랫폼별 영역(Android: components, intents, storage, network, native) 중 완료되지 않은 영역을 반환한다.
- `session_manager.py`는 여러 타겟의 헌트 세션을 조회·생성·갱신한다.
- `acquisition_report.json`처럼 변환 스크립트 없이 스키마만 주고 에이전트가 작성하는 산출물도 있다. 또한 일부 유틸리티(`hunt.py`, `target_selector.py`, `poc_generator.py`)는 지시문에 명시적 호출이 없고 에이전트가 판단해 사용한다.

### 실습에서 관찰한 점

학습용 앱(디버그 빌드)에 ACQUIRE·RECON 스크립트 일부를 직접 실행해 보았다.

- `extract_apk.py`는 APK를 풀고 apktool·jadx를 실행해 `structure.json`(앱 정보, 매니페스트 요약, DEX·네이티브 라이브러리 목록, 관심 파일 목록)을 만든다. 구조 파악이 목적이라면 이 단계만으로도 유용하다.
- jadx가 0이 아닌 종료 코드를 반환해도 Java 파일이 만들어졌으면 `partial_success`로 처리한다. 대형 앱에서는 흔한 상태다.
- 관심 파일 목록은 `res/` 아래 일반 리소스 XML을 제외하도록 되어 있지만, 경로 구분자가 `\`인 Windows 환경에서는 접두사 비교가 맞지 않아 레이아웃·색상 등 수백 개의 리소스 XML이 전부 config로 잡혔다. 도구를 다른 OS에서 실행할 때는 경로 처리 차이로 결과가 달라질 수 있다.
- `acquisition_report.json`은 원래 iOS 복호화 성공 여부(full/partial)로 RECON 진행 범위를 정하는 데 쓰이므로, Android만 분석할 때는 대부분의 필드가 비어 있어도 정상이다.
- `manifest_analyzer.py`는 디버그 빌드에서 `debuggable=true`(CRITICAL), `allowBackup=true`(MEDIUM)를 표시했다. 다만 두 항목 모두 never-submit 규칙에 해당하므로 단독으로는 finding이 되지 않는다.

### 프로그램 ROI 점수 (`target_selector.py`)

여러 버그바운티 프로그램 중 어디를 헌팅할지 고를 때 참고하는 100점 만점 점수다.

| 항목 | 배점 | 기준 |
| --- | --- | --- |
| 모바일 자산 | 20 | iOS와 Android 모두 있으면 20, 하나만 있으면 12 |
| 바운티 범위 | 25 | 최고 보상 1만 달러 이상 25 ~ 보상 없음 0 |
| 응답 시간 | 15 | 3일 이내 15 ~ 30일 초과 0 |
| 범위 명확성 | 15 | 바이너리 분석 허용 여부, 제외 항목 수 |
| 공개 이력 | 15 | 공개된 모바일 리포트가 많을수록 높음 |
| 경쟁도 | 10 | 공개 리포트가 적을수록 높음(미개척) |

70점 이상 STRONG_HUNT, 50점 이상 HUNT, 30점 이상 CONSIDER, 그 미만 SKIP으로 추천한다.

### PoC와 CVSS

- `poc_generator.py`는 finding 유형에 따라 재현용 산출물을 만든다. exported 컴포넌트는 `adb shell am start`, ContentProvider는 `adb shell content query`, 딥링크는 `am start -a VIEW -d`, 브로드캐스트는 `am broadcast` 명령을 만들고, WebView·암호·인증·저장소 관련 finding에는 Frida 관찰 스크립트를 생성한다.
- `cvss_mobile_calculator.py`는 CVSS 3.1 점수를 계산하며 모바일 공격 벡터를 다음과 같이 해석한다.

| AV | 모바일에서의 의미 | 예시 프로필 |
| --- | --- | --- |
| Network | 링크 클릭 등 원격에서 트리거 가능 | 딥링크 하이재킹, WebView JS 브리지, 하드코딩된 클라우드 키 |
| Local | 같은 기기의 악성 앱이 필요 | exported 컴포넌트, Provider SQL 인젝션, 브로드캐스트 가로채기, Intent Redirection(Scope Changed) |
| Physical | 기기에 물리적으로 접근해야 함 | 백업 추출 |

### 사용자 개입이 필요한 지점

- 분석 범위가 불명확해 확인을 요청할 때
- 에뮬레이터에 앱을 설치해야 할 때
- 앱 파일을 자동으로 확보하지 못했을 때
- 최종 finding과 보고서를 검증할 때

---

## 4. 검증 게이트

MobHunt는 찾은 취약점을 **버리는 작업**을 가장 중요하게 여긴다.

### 1차 자동 게이트 (`validate.py` + `mobile_gates.py`)

오케스트레이터가 서브 에이전트 없이 직접 실행하는 기계적 검사다.

| 검사 | 내용 | 결과 |
| --- | --- | --- |
| never-submit | vuln_class·제목을 NS-01~NS-10 규칙과 매칭 | 체인 불가 규칙이면 KILL, 체인 가능 규칙이면 CHAIN_REQUIRED |
| 범위 정합성 | 바이너리 분석 허용 여부, 클라이언트 단 finding 수용 여부, 플랫폼, 제외 항목과 대조 | 범위 밖이면 KILL |
| 신뢰도 | LOW이거나, 근거·테스트 명령 없는 MEDIUM | 경고만 추가 (판단은 validator에 맡김) |
| 플랫폼별 | targetSdk < 31에서만 성립하는 암묵적 export, API 31에서 기본값이 바뀐 PendingIntent mutability 등 | 버전 확인 경고 추가 |

KILL은 `killed/`로, 나머지(CHAIN_REQUIRED, NEEDS_REVIEW)는 모두 `needs_review/`로 보낸다. 최종 판정은 아래의 validator 에이전트가 내린다.

### Quick Triage (2분)

1. 변조하지 않은 일반 기기에서 공격할 수 있는가?
2. 공격자가 실제로 얻는 것이 있는가?
3. never-submit 목록에 해당하지 않는가?

하나라도 실패하면 이유를 기록하고 폐기한다.

### Mobile 7-Question Gate

| # | 질문 | 확인 내용 |
| --- | --- | --- |
| 1 | 익스플로잇 가능성 | 루팅하지 않은 일반 기기에서 실제로 공격할 수 있는가 |
| 2 | 범위 정합성 | 프로그램이 해당 앱과 테스트 방법을 허용하는가 |
| 3 | 자산 확인 | 실제 배포 중인 프로덕션 빌드인가, 패키지명이 범위와 일치하는가 |
| 4 | 접근 실현성 | 일반 사용자 수준에서 공격할 수 있는가, ADB·개발자 모드·루팅·높은 권한이 필요하지 않은가 |
| 5 | 신규성 | 문서화된 OS의 정상 동작이나 알려진 제한이 아닌가 |
| 6 | 피해 증명 | 공격자가 얻는 데이터·권한을 구체적으로 보여 줄 수 있는가 |
| 7 | never-submit | 단독으로 제출할 가치가 없는 항목이 아닌가 |

가장 많이 탈락하는 질문은 6번(피해 증명)이다. "exported 컴포넌트가 있다", "바이너리에서 키를 발견했다"만으로는 부족하고, 키라면 "어디에 쓰이는가 → 공격자가 쓸 수 있는가 → 어떤 권한·데이터를 얻는가"까지 증명해야 한다.

### never-submit 목록 (`tools/validation/mobile_gates.py`)

| ID | 단독 제출 금지 항목 | 체인으로 재검토 가능 |
| --- | --- | --- |
| NS-01 | 인증서 피닝 부재 | 가능 |
| NS-02 | `allowBackup=true` | 가능 |
| NS-03 | 프로덕션 앱의 `debuggable=true` | 불가 |
| NS-04 | 루팅·탈옥 탐지 부재 | 불가 |
| NS-05 | 평문 통신 허용 설정 | 가능 |
| NS-06 | 최신 OS에서 바이너리 보호 기법 부재 | 불가 |
| NS-07 | 앱 번들의 자체 서명 인증서 | 불가 |
| NS-08 | 분석 SDK의 데이터 수집 | 불가 |
| NS-09 | iOS 16 이상에서 클립보드 접근 | 가능 |
| NS-10 | 코드 난독화 부재 | 불가 |

예를 들어 "인증서 피닝 없음"만으로는 취약점이 아니지만, 실제 TLS 관련 문제와 세션 토큰 탈취가 함께 증명되는 체인이라면 다시 가치가 생긴다.

### Post-validation Gate

| Gate | 내용 |
| --- | --- |
| Gate 0 현실성 | 지금 실제 기기나 에뮬레이터에서 바로 시연할 수 있는가 (30초 점검) |
| Gate 1 공격자 이득 | 공격 전후로 공격자가 얻는 것이 달라지는가 |
| Gate 2 중복 제거 | 공개된 보고서·권고와 중복되지 않는가, 앱 버전이 최신인가 |
| Gate 3 보고서 품질 | 제목, 재현 절차, 증거, 예상 피해가 제출 기준을 충족하는가 |

### 최종 판정

| 판정 | 처리 |
| --- | --- |
| PASS | `validated/`로 이동, 제출 후보 |
| KILL | 탈락 사유와 함께 `killed/`로 이동 |
| DOWNGRADE | 심각도를 낮춰 검증된 finding으로 처리 |
| CHAIN_REQUIRED | 단독으로는 피해가 부족하므로 다음 반복에서 다른 finding과 연결해 재검토 |

### LOOP 종료 조건

다음 중 하나를 만족하면 종료한다.

1. 검증된 finding이 2개 이상이다.
2. 모든 취약점 클래스를 확인하고 dead-end 기록까지 남겼다.
3. 모든 헌터가 이상 없다고 보고했다.
4. 최대 반복 횟수(비용 설정에 따라 다름)에 도달했다.

---

## 5. 정리

- `.md` 파일(에이전트·스킬·규칙)은 **누가 무엇을 어떤 기준으로 판단할지**를 정의하고, `.py`/`.sh` 스크립트는 그 판단에 필요한 원재료(정적 분석 결과, 검증 게이트 판정, 보고서 초안)를 기계적으로 만든다. 에이전트가 스크립트를 호출하고, 결과를 읽어 판단한 뒤 다음 에이전트로 넘기는 구조다.
- AI가 APK를 바이트 단위로 직접 분석하는 것이 아니라, 기존 보안 분석 도구를 실행하고 그 결과를 종합·추론하는 역할을 한다.
- 정적 분석 중심이라는 한계도 분명하다. 대부분의 기능이 서버와 상호작용하는 앱은 클라이언트 코드만으로 서버 쪽 인가 로직을 판단할 수 없다. source에서 sink로 이어지는 흐름이 누락되거나 실제로 실행되지 않는 경로가 후보로 잡혀 오탐이 늘 수 있고, 강한 난독화·안티디버깅이 적용된 앱에는 다른 분석 방법을 유연하게 적용하기 어렵다.
- 모바일 버그바운티에서는 서버를 직접 공격하기보다 기기에 설치된 클라이언트 코드를 정적으로 분석하는 경우가 많다. 보상으로 이어진 보고서의 공통점은 명확한 증거(PoC)다. 순정 기기에서 `adb logcat`으로 앱이 민감 정보를 출력하는 한 줄을 보여 주는 것만으로도 충분한 증거가 될 수 있다.

### 필요 도구

| 구분 | 도구 |
| --- | --- |
| 필수 | Claude Code, Python 3.9+, Ghidra (`GHIDRA_HOME` 설정) |
| Android | jadx, apktool, adb |
| iOS | ipatool, Xcode CLI Tools (`otool`, `codesign`, `plutil`, `nm`, `lipo`, `strings`), Apple Silicon Mac |
| SAST (`requirements.txt`로 설치) | Semgrep (AST 패턴 매칭), Mariana Trench (Android taint 분석) |
| 선택 | Frida, Binary Ninja |

`tools/` 아래 Python 분석 스크립트는 대부분 표준 라이브러리(`argparse`, `json`, `plistlib`, `subprocess`, `zipfile` 등)만 사용한다. `requirements.txt`의 패키지는 MobHunt가 외부에서 실행하는 분석 도구들이다.
