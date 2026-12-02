---
title: 최신 보안 사고 사례 분석 2 - Miasma: Red Hat npm Supply Chain Worm (2026.6)
cat: notes
date: 2026.12.02
summary: VS Code 확장 프로그램으로 뚫린 개발자 계정이 어떻게 npm 패키지와 클라우드까지 위협했는지 분석
---

## 들어가기 전

지난 글에서 다룬 Axios 사건에 이어서 최근 1년 안에 일어난 공급망 공격 사고 중 두 번째로 **Red Hat** 사건을 자세히 들여다본다. Axios가 "사람을 속이는 사회공학 공격으로 관리자 계정을 탈취해 CI/CD를 건너뛰고 직접 배포"한 사건이었다면 Red Hat은 **개발자의 컴퓨터(엔드포인트) 침해 → 정상 배포 절차(CI/CD)를 그대로 타고 들어감 → 클라우드 자격증명까지 탈취**라는 침투당한 경로와 노린 대상이 전혀 다른 사건이다.

공식 명칭은 Red Hat 보안 공지 기준 "RHSB-2026-006 Supply chain compromise of @redhat-cloud-services npm packages"이며 쓰인 악성코드 이름을 따 업계에서는 "Miasma: Red Hat npm Supply Chain Worm"으로도 불린다.

## 개요

| 항목 | 내용 |
|---|---|
| 발생일 | 2026년 5월 29일 침해, 6월 1일 공격 확인, 6월 17일 종결 |
| 대상 | `@redhat-cloud-services` npm 패키지 32개 |
| 악성 도구 | Miasma (Mini Shai-Hulud 계열) |
| 공격 방식 | 악성 VS Code 확장 → GitHub 계정 침해 → CI/CD 경유 배포 |
| 영향 | 제품/고객 환경에는 영향 없음 (Red Hat 발표 기준) |

Red Hat은 리눅스 운영체제(RHEL)와 여러 오픈소스 기업용 소프트웨어를 만드는 회사다. 2026년 6월, 이 회사가 올리는 npm 패키지 32개가 악성코드에 감염된 버전으로 배포됐다. 이 사건은 Axios와 비슷하게 계정이 뚫려서 생긴 일이지만 뚫린 경로와 노린 대상이 달랐다.

## 근본 원인

공격의 시작은 악성코드가 담긴 VS Code 확장 프로그램이었다. Red Hat 소속 개발자가 평소 쓰던 코드 편집기(VS Code)에 이 악성 확장 프로그램을 직접 설치하면서 시작됐다. 확장 프로그램이 실행되며 이 개발자의 GitHub 계정이 침해됐고 공격자는 이 계정으로 `RedHatInsights` GitHub 조직의 저장소에 검토 없이 코드를 올렸다.

여기서부터는 Red Hat 자체 배포 과정을 그대로 이용했다. 올라간 코드가 자동 배포(GitHub Actions) 과정에서 실행되며 OIDC 토큰(배포 때 잠깐 발급되는 인증)을 받았고 이 토큰으로 `@redhat-cloud-services` 아래의 패키지 32개(96개 버전)가 npm에 악성 버전으로 올라갔다. 이때 쓰인 악성코드는 Miasma라는 도구인데 2025년에 유행한 자기 복제형 npm 웜인 Shai-Hulud를 더 작고 간단하게 다시 만든 변형이라 Mini Shai-Hulud 계열로도 불린다. 사용자가 `npm install`하는 순간 설치 전 스크립트(preinstall)가 실행돼, 환경 변수·npm/GitHub 토큰·SSH 키뿐 아니라 AWS·GCP·Azure에서 그 컴퓨터가 쓸 수 있는 클라우드 신원까지 수집했다.

전체 흐름을 그림으로 보면 이렇다.

```mermaid
graph TD
    A[개발자가 악성 VS Code 확장 설치] --> B[개발자의 GitHub 계정 침해]
    B --> C[저장소에 검토 없이 코드 push]
    C --> D[CI/CD 자동 배포 과정 실행]
    D --> E[OIDC 토큰 발급받음]
    E --> F[npm에 악성 패키지 32개 배포]
    F --> G[사용자가 npm install]
    G --> H[preinstall 스크립트 실행]
    H --> I[토큰·SSH 키·클라우드 신원 탈취]
    style A fill:#f66,stroke:#900,color:#fff
    style I fill:#f66,stroke:#900,color:#fff
```

근본 원인을 정리하자면 개발자 PC(엔드포인트) 하나의 침해가 계정 → 저장소 → CI/CD → npm 배포 → 클라우드 자격증명까지 한 줄로 이어졌다는 것이다. 공급망의 한 지점(엔드포인트)만 뚫려도 그 뒤에 연결된 모든 단계가 공격자의 손에 들어갈 수 있다는 걸 보여준 사례다.

이 사건에서 중요한 건, **OIDC 토큰 자체는 정상적으로 발급됐다**는 점이다. OIDC(OpenID Connect)는 "나는 이 저장소의 이 배포 작업이 맞다"고 그때그때 증명하고 아주 짧은 시간만 쓸 수 있는 임시 인증을 받는 방식이라, 비밀번호나 npm 토큰처럼 한 번 훔치면 계속 쓸 수 있는 장기 토큰보다 안전하다고 여겨진다. 하지만 그 토큰을 발급받는 CI/CD 과정 자체가 이미 침해된 개발자 계정의 코드로 실행되고 있었기 때문에, 좋은 인증 방식을 쓰고 있었다는 사실만으로는 막을 수 없었다.

## 대응 방법

Red Hat이 공개한 대응은 다음과 같다.
 
- 침해된 사용자·자동화 토큰을 모두 폐기했다.
- 악성 패키지와 침해된 버전을 npm에서 제거했다.
- 문제가 있었던 push protection(의심스러운 커밋을 걸러내는 장치) 인프라를 수정했다.
- 포렌식을 위해 영향받은 엔드포인트를 격리했다.
- 악성 VS Code 확장 프로그램의 확산을 6월 1일에 차단했다.
- 빌드 및 의존성 추적 분석을 거쳐, 제품 빌드에는 침해된 버전이 포함되지 않았다고 확인했다.
Red Hat은 "고객이 취해야 할 조치는 없다"고 공식 발표했고, 6월 17일 사건을 종결 처리했다.

## 미흡했던 부분

- **검토 없이 올라간 코드**
부모 커밋이 없는 orphan commit을 RedHatInsights라는 저장소에 직접 push해서 코드 검토 절차 자체를 전부 건너뛰었다. 오펀 커밋은 기존 브랜치 히스토리와 연결되지 않는 독립적인 커밋으로 공격자는 PR 기반 리뷰하고 승인하는 절차를 애초에 밟지 않아도 되는 git의 구조적 허점을 악용한 것이다.
이 오펀 커밋에는 Github Actions workflow파일인 ci.yaml과 스크립트 파일인 _index.js가 들어있었다.

*Orphan commit은 Git에서 어떤 브랜치나 태그에서도 더 이상 참조하지 않는 커밋을 말한다.
A ── B ── C (main)

X (secret-branch, 이게 바로 오펀 커밋)

- **OIDC가 악성 코드에 토큰을 발급해줬다**
해당 오펀 커밋이 심어 놓은 workflow는 아무 브랜치에나 push가 일어나면 트리거되도록 설정되어 있었고 id-token: write 권한으로 Github OIDC indentity 토큰을 요청한 뒤 이 토큰으로 난독화된 _index.js를 실행해서 npm에 패키지를 직접 배포했다.
따라서 악성 버전에도 유효한 SLSA 출처 증명이 붙어 배포되었다. 출처 증명 시스템은 빌드 과정이 기록대로 이뤄졌는지만 확인하지 그 빌드를 트리거한 workflow 파일 자체가 악성인지는 판단하지 못한다는 것이다.

- **Push Protectin**
평범한 레포지토리에 id-token: write 권한으로 npm 배포 토큰을 요청하는 새 workflow파일이 리뷰도 없이 오펀 커밋 형태로 갑자기 추가되는 것 자체가 강력한 악성 이상 징후인데 Red Hat에서는 push protection을 수정했다고만 밝혀서 이런 패턴을 걸러내는 정책이 사전에 미흡했던 것이다.

*Push Protection이란 Github의 보안 기능 중 하나로 게발자가 시크릿을 포함한 코드를 원격 저장소에 push하려고 할 때 이를 차단하는 기능이다.

- **탐지 공백**
OX Security에서는 해당 커밋이 5월 29일에 나타났다 지적했다. 이는 공격이 처음 심어진 날짜와 동일하다. 하지마나 외부 보안업체들이 이걸 포착해 공개한 건 6월 1일으로 적어도 3일은 공격자가 아무에게도 걸리지 않고 활동한 셈이다.

- **악성코드의 정교함**
설치된 페이로드인 index.js는 eval()가 ROT 기반 문자열 디코딩으로 숨겨진 난독화된 코드였다. 그리고 이 파일이 실행되면 2차 페이로드를 구동해서 Gihub, npm, AWS 등의 자격증명을 수집했다. 

## 참고 자료

1. [Snyk: Red Hat npm 패키지 공격 (Miasma)](https://snyk.io/blog/miasma-supply-chain-attack-malicious-code-redhat-cloud-services-npm-packages/)
2. [Red Hat 공식 보안 공지 (RHSB-2026-006)](https://access.redhat.com/security/vulnerabilities/RHSB-2026-006)
