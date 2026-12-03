---
title: 논문 리뷰 - Death Is Not the End, 컨테이너 취약점은 죽는 게 끝이 아니다?
cat: research
date: 2026.11.16
summary: IEEE S&P 2026 논문으로 살펴본 보안 패치가 컨테이너 이미지까지 전달되지 않는 이유
---

| 항목 | 내용 |
| --- | --- |
| 제목 | [Death Is Not the End: A Longitudinal Study on the Impact of Automatic Updates on Container Vulnerability Lifespans](https://obj.umiacs.umd.edu/security-paper/docker_patching_sp26.pdf) |
| 학회 | IEEE Symposium on Security and Privacy (S&P) 2026 |
| 저자 | Simge Tekin, Octavian Suciu, Sungsu Kwag, Yonghwi Kwon, Tudor Dumitraș |
| 분야 | 클라우드, 컨테이너, 소프트웨어 공급망 보안 |

보안 패치가 출시되어도 내가 쓰는 컨테이너 이미지에 자동으로 반영된다는 보장은 없다. 이 논문에 따르면 상속된 취약점(inherited vulnerability, base image에서 물려받은 취약점)의 78%가 취약점 공개 30일 후에도 해결되지 않았다.

## 이 논문을 고른 이유와 학회의 위상과 논문의 의미

### 왜 이 논문을 골랐나?

클라우드 관련 보안 논문을 리뷰하고 싶었다. 이 논문은 클라우드에서 널리 쓰는 컨테이너를 다루고 "패치가 나오면 내 이미지도 안전해지는가?"라는 질문에 대규모 데이터로 답한다는 점에서 선택했다.

### IEEE S&P는 어떤 학회인가

IEEE S&P는 [1980년부터 이어진](https://ieee-security.org/TC/SP-Index.html) 컴퓨터 보안 분야의 대표 학회다. USENIX Security, ACM CCS, NDSS와 함께 [보안 4대 학회](https://www.os.is.s.u-tokyo.ac.jp/en/news/2026-03-10_ieeesp2026/)로 꼽히며, 학술대회 등급인 [CORE에서 최고 등급인 A*](https://cs-conference-ranking.org/conference/sp)로 소개된다.

학회 통계 사이트에 따르면 [2026년에는 1,994편이 제출되어 253편이 채택](https://csconfstats.xoveexu.com/conferences/ieee-s-p/)되었다. 채택률은 약 12.7%로, 대략 8편 중 1편만 통과한 셈이다.

### 이 논문의 의미

- **관점의 전환:** 특정 시점의 취약점 개수가 아니라 약 6년 반의 lifecycle을 추적했다. 저자들은 Docker 생태계의 취약점 수명을 다룬 첫 종단(longitudinal) 연구라고 밝힌다.
- **공개 자원:** 데이터셋과 EOL 확인 도구를 공개했다고 밝혔다. 논문 부록의 meta-review도 새 데이터와 도구를 기여로 꼽았다.
- **산학 협력:** [메릴랜드대와 Google Research의 연구](https://cyber.umd.edu/news/story/umd-study-finds-critical-cloud-security-patches-often-never-reach-their-destination)로, 메릴랜드대는 2026년 6월 8일 이를 소개하는 기사를 냈다.

## 읽기 전 세 가지 질문

**이 논문이 다루는 문제는 무엇인가?**
Docker 이미지에 포함된 취약점은 얼마나 오랫동안 해결되지 않고 그 이유는 무엇일까?

**왜 이 문제가 중요한가?**
컨테이너 이미지는 보통 다른 이미지를 기반으로 만든다. 그래서 기반 이미지에 취약점이 있으면 그것을 가져다 만든 이미지에도 같은 취약점이 들어갈 수 있다.

**기존 연구는 무엇이 부족했는가?**
기존 연구는 주로 특정 시점의 이미지를 조사해 취약점이 얼마나 많은지를 분석했다. 같은 태그의 이미지가 시간이 지나며 어떻게 바뀌는지는 충분히 추적하지 않았다. 그래서 취약점이 언제 해결되는지, 왜 해결되지 않는지 알기 어려웠다.

## 배경과 문제의식

### 먼저 알아둘 용어

- **이미지(image):** 애플리케이션 실행에 필요한 파일과 환경을 묶은 것
- **FROM:** Dockerfile에서 어떤 이미지를 기반으로 만들지 지정하는 명령
- **base image:** `FROM`으로 가져오는 기반 이미지
- **tag:** 이미지에 붙이는 이름표. `python:3-slim`에서 `3-slim`이 태그다.
- **digest:** 이미지 내용으로 정해지는 고유 식별값
- **CVE:** 공개된 취약점에 붙는 식별 번호
- **EOL(End of Life):** 지원 종료. 이 논문에서는 태그에 더 이상 업데이트가 나오지 않는 상태를 말한다. 이미지는 계속 내려받을 수 있다.

### 이미지는 계층적으로 이어짐

컨테이너 이미지는 불변(immutable)이다. 서버에 접속해 패키지를 업데이트하는 대신, 이미지를 새로 빌드해 배포해야 패치가 반영된다.

이미지는 `FROM`을 통해 dependency chain(의존 관계의 사슬)을 이룬다.

```mermaid
flowchart LR
  A["debian:bullseye-slim<br/>(원천)"] --> B["openjdk:8-jdk-slim<br/>(중간층)"]
  B --> C["orientdb:2.2.37"]
  C --> D["orientdb:2.2.37-spatial<br/>(최종)"]
```

화살표 왼쪽이 base image. 원천 이미지가 패치되고 그 위의 이미지들이 차례로 다시 빌드되면 패치가 최종 이미지까지 전달된다. 많은 개발자가 이 자동 전달에 의존한다.

### 실제로 자동 패치를 기다리는 개발자들

저자들은 Python, Node, Nginx, official-images의 GitHub 저장소에서 업데이트 지연과 관련된 이슈(Issue, 문제를 제보하고 토론하는 게시글) 54건을 골랐다. 두 연구자가 내용을 읽고 지연 원인별로 분류했다. 한 이슈가 여러 원인에 해당할 수 있다.

| 관찰된 상황 | 이슈 수 |
| --- | --- |
| 관리자가 base image 업데이트를 기다림 | 27 |
| 누가 고쳐야 하는지 혼란 | 9 |
| 태그의 유지보수 상태를 혼동 | 6 |

### 자동 전달이 끊긴 사례: CVE-2021-46828

원천 이미지의 `libtirpc` 패키지에 있던 서비스 거부(DoS) 취약점이 위의 dependency chain을 따라 전달된 사례다.

1. 2022-08-02: 중간층 `openjdk:8-jdk-slim`이 EOL이 된다.
2. 2022-08-23: 원천 `debian:bullseye-slim`이 취약점을 패치한다.
3. 중간층은 더 이상 업데이트되지 않으므로 패치가 위로 전달되지 않는다.
4. 2022-09-15: `orientdb:2.2.37`이 base image를 `eclipse-temurin:8`로 바꾼 뒤에야 패치가 반영된다.

패치는 있었지만 전달 경로가 끊겨 있었다. 이런 일은 얼마나 흔하고 취약점은 얼마나 오래 남을까? 에서 시작되었다.

## 태그의 변화를 따라 취약점의 lifecycle을 추적

핵심 아이디어는 두 가지다.

1. 이미지를 한 시점의 스냅샷이 아니라 **lineage**로 본다.
2. 취약점의 결말을 패치 하나로만 보지 않는다. 패치될 수도 있지만 그 전에 EOL이 되어 해결 경로가 막힐 수도 있다.

### 1. Lineage

Lineage는 **한 태그가 시간에 따라 가리켜 온 이미지들을 순서대로 모은 것**이다. 원래 '혈통, 계보'라는 뜻이니 태그의 이력이라고 이해하면 쉽다. Git에 비유하면 tag는 브랜치, digest는 커밋과 비슷하다.

어떤 lineage가 다른 lineage의 이미지를 모두 포함하고 더 많은 이미지를 가지면 **super-lineage**라고 한다.

```mermaid
flowchart LR
  subgraph S["alpine:3.13 lineage (super-lineage)"]
    direction LR
    subgraph T["alpine:3.13.9 lineage (sub-lineage)"]
      A["digest A<br/>3.13.9 빌드"] --> B["digest B<br/>3.13.9 재빌드"]
    end
    B --> C["digest C<br/>3.13.10"]
  end
```

위 그림의 digest는 설명용 예시다. 어떤 태그의 super-lineage가 많을수록 그 태그는 더 구체적인(좁은) 태그다.

### 2. 상속된 취약점이 해결되는 세 가지 방법

| 방법 | 의미 | 수행 방식 |
| --- | --- | --- |
| implicit update (암묵적 업데이트) | 같은 base 태그가 갱신된 뒤 다시 빌드 | 자동 |
| explicit update (명시적 업데이트) | `FROM`의 버전이나 태그를 변경 | 하위 이미지 관리자가 직접 |
| overwrite (덮어쓰기) | `apt upgrade` 등으로 해당 패키지를 직접 수정 | 하위 이미지 관리자가 직접 |

여기서 두 가지 lineage를 구분해야 한다.

- **base lineage:** `FROM`에 적은 base 태그의 이력. EOL이 되면 implicit update가 끊긴다. explicit update나 overwrite는 여전히 가능하다.
- **main lineage:** 지금 분석하는 이미지 태그의 이력. EOL이 되면 새 이미지가 나오지 않아 해결 경로가 막힌다.

예를 들어 `orientdb:2.2.37`을 분석하면 `orientdb:2.2.37`의 이력이 main lineage, `openjdk:8-jdk-slim`의 이력이 base lineage다.

### 3. Multi-state Survival Analysis

Survival analysis는 원래 의학에서 '어떤 사건이 일어나기까지 걸리는 시간'을 분석할 때 많이 쓰는 통계 방법이다. 이 논문은 취약점 하나를 환자 한 명처럼 보고 시간이 지나며 어떤 상태가 되는지 추적한다.

단순히 "발생 → 패치"만 보면 EOL처럼 패치를 가로막는 사건을 반영하지 못한다. 그래서 여러 상태를 두는 multi-state 방식을 쓴다.

| 용어 | 쉬운 설명 |
| --- | --- |
| competing risk | 한 사건이 일어나면 다른 사건이 막히는 관계. 예: 패치 전에 EOL 발생 |
| censoring | 관측이 끝날 때까지 결과가 나오지 않은 상태 |
| Aalen-Johansen estimator | 시간이 지나며 각 상태에 도달할 확률을 추정하는 방법 |
| Cox regression | 어떤 요인이 사건의 발생 속도와 관련 있는지 분석하는 방법 |
| HR (Hazard Ratio) | 비교 대상 대비 사건이 일어나는 속도의 비율 |

### 4. 데이터와 분석 과정

1. Docker Official Images 137개 애플리케이션의 2018년 1월~2024년 7월 이력을 `repo-info` 저장소에서 복원한다.
2. digest로 과거 이미지를 내려받아 Trivy로 스캔한다. Trivy는 이미지 안의 패키지를 취약점 데이터베이스와 대조하는 오픈소스 스캐너다.
3. 이미지의 레이어 정보와 Dockerfile의 `FROM`을 이용해 base lineage를 찾는다.
4. 취약점이 생긴 시점, 공개 시점, 패치 시점, EOL 시점을 이어 lifecycle을 계산한다.

분석 규모는 이미지 756,313개, 고유 CVE 9,156개, lineage 21,598개다.

## 자동 업데이트는 빠르지만 끊기면 취약점이 오래 남는다

### 자동 업데이트 자체는 빠르다

- 애플리케이션 새 버전이 이미지로 나오기까지 평균 5.7일(중앙값 2.3일)이 걸린다.
- implicit update는 평균 3.7일(중앙값 1일), explicit update는 평균 242일(중앙값 74일)이 걸린다.

### 그래도 많은 취약점이 남는다

| 상속된 취약점의 지표 | 결과 |
| --- | --- |
| 공개 후 30일 안에 해결 | 22% |
| 관측 기간 끝까지 미해결 | 28.4% |
| base lineage의 EOL 때문에 막힘 | 11% |
| implicit update로 해결 | 63.8% |
| explicit update로 해결 | 4.5% |
| overwrite로 해결 | 3.3% |
| PoC(취약점 증명 코드) 공개 후 30일 안에 해결 | 5.4% |

상속되는 즉시 overwrite한 경우까지 포함하면 overwrite 비율은 15%로 오른다.

### Dependency chain이 깊을수록 불리하다

depth 1은 바로 아래의 base image에서, depth 2 이상은 그보다 더 아래에서 온 취약점이다.

| 취약점이 온 depth | base EOL에 막힘 | implicit update로 해결 |
| --- | --- | --- |
| 1 | 10% | 65% |
| 2 | 14% | 62% |
| 3 이상 | 23% | 55% |

### 자동 패치 속도와 관련된 요인

HR이 1보다 작으면 비교 대상보다 implicit update를 통한 해결이 느리고, 1보다 크면 빠르다는 뜻이다.

- **base image 관리 주체:** Docker 커뮤니티가 관리하면 upstream 커뮤니티 대비 HR 0.44다. 여기서 upstream 커뮤니티는 NGINX처럼 해당 소프트웨어 프로젝트 쪽의 관리자들을 말한다.
- **base 태그의 구체성:** super-lineage가 하나 늘 때마다 HR 0.94다. 7개면 0.94⁷ ≈ 0.65로 해결 속도가 약 35% 낮다.
- **base image의 인기:** pull(내려받기) 수가 High인 그룹은 Low 대비 HR 1.23이다.

### 결과가 나타내는 것

자동 업데이트는 빠르고 해결의 대부분을 담당한다. 하지만 그만큼 의존도가 높아서 base가 EOL이 되면 사람이 직접 개입해야 한다. 그런데 explicit update와 overwrite의 비중은 낮았다. 결국 자동화를 갖추는 것과 함께 자동화가 끊긴 것을 알아차리는 장치가 필요하다는 것이다.

## 한계와 아쉬운 점

### 논문이 밝힌 한계

- 결과는 프로젝트별 유지보수 정책과 빌드 인프라에 따라 달라질 수 있다.
- 비공식 이미지는 16개 애플리케이션을 한 달 동안만 비교했다.
- 연도별 추세 분석은 각 취약점을 1년까지만 관측해 1년 뒤에 일어난 일은 반영되지 않는다.
- GitHub 이슈 분석은 54건이며 두 분류자의 판단이 얼마나 일치했는지 나타내는 수치는 보고하지 않았다.

### 내가 보기에 아쉬운 점

공식 이미지 중심의 분석이고 데이터가 2024년 7월까지다. 부록의 meta-review도 더 넓은 이미지 범주와 최신 데이터가 필요하다고 지적했다.

## 패치가 출시되는 것과 내 이미지에 반영되는 것은 다르다는 점

가장 흥미로운 점은 자동화가 평소에 잘 작동하기 때문에 오히려 방심할 수 있다는 것이다. 보통은 패치가 빠르게 반영되기 때문에 어느 계층에서 EOL이 발생해도 눈치채기 어렵다. 태그를 고르는 일은 단순한 버전 선택이 아니라 앞으로 어떤 경로로 패치를 받을지 정하는 일이기도 했다.

방법론에서는 "아직 해결되지 않음"과 "EOL 때문에 해결되기 어려워짐"을 구분한 점이 인상적이었다. 두 상황은 필요한 대응이 다르기 때문이다.

### 논문에서 제시한 권고

- CI/CD(빌드·테스트·배포 자동화 과정)에 EOL 추적을 넣고 대체 lineage를 제안한다. 저자들은 EOL 확인 도구(tool.vulineage.com)도 공개했다.
- 버전 표기만 믿지 말고 sub/super-lineage 관계를 보고 base 태그를 고른다.
- unit test와 regression test를 갖춰 explicit update의 부담을 낮춘다.
- overwrite는 base가 EOL인데 옮기기 어려운 경우처럼 제한된 상황에서 테스트와 함께 사용한다.

### 내가 생각한 확장 아이디어

- **Reachability 결합:** 실행 중 실제로 사용되는 패키지의 취약점만 골라 다시 분석한다.
- **자동 마이그레이션:** EOL을 감지하면 base image를 바꾸는 PR을 만들고 테스트까지 실행한다.
- **다른 생태계에 적용:** npm, PyPI, Helm chart, VM 이미지, GitHub Actions에서도 중간 계층의 지원 중단이 패치를 막는지 확인한다.

## 앞으로 할 것

### 1. 더 읽을 논문

- Shu et al., A Study of Security Vulnerabilities on Docker Hub (CODASPY 2017): Docker Hub의 취약점과 전파
- Liu et al., Understanding the Security Risks of Docker Hub (ESORICS 2020): 가장 가까운 선행 연구
- Haque & Babar, Well Begun is Half Done (SANER 2022): base image 취약점의 악용 가능성
- Nappa et al., The Attack of the Clones (IEEE S&P 2015): 공유 코드와 패치 지연

### 2. 다른 분야 적용

패키지 의존성에서 유지보수가 중단된 중간 라이브러리가 패치를 막는 비율을 측정할 수 있을 것 같다.

### 3. 직접 재현하고 비교할 것

- `python`, `nginx`, `node` 이미지에서 넓은 태그와 좁은 태그를 골라 Trivy로 스캔한다.
- 같은 애플리케이션을 지원 중인 base와 EOL base로 각각 빌드해 비교한다.
- `apt-get upgrade`를 추가한 빌드의 CVE 감소량, 이미지 크기, 동작 이상을 기록한다.
- 몇 주 간격으로 다시 스캔해 digest와 CVE 변화를 비교한다.

```bash
# 이미지의 취약점을 스캔해 JSON 파일로 저장
trivy image --format json -o python-slim.json python:3-slim

# 태그가 현재 가리키는 digest 확인
docker buildx imagetools inspect python:3-slim
```

이 부분은 논문의 6년 추적을 재현하는 것이 아니라 태그에 따른 차이를 확인하는 수준이다.

### 4. 프로젝트로 발전시킨다면

Dockerfile을 입력하면 dependency chain을 따라가며 EOL 계층을 경고하고 대체 태그를 추천하는 GitHub Action을 만든다. 직접 base의 EOL 탐지, 더 깊은 계층 추적, 교체 PR 자동 생성을 차례대로 수행하는 프로젝트로 발전시킬 수 있다.

## 논문 요약

- **문제:** 컨테이너 생태계는 자동 업데이트에 의존하지만 취약점이 실제로 얼마나 오래 남는지는 충분히 밝혀지지 않았다.
- **방법:** GitHub 이슈 54건을 분석하고, Docker Official Images 137개 애플리케이션의 이력을 lineage와 multi-state survival analysis로 추적했다.
- **결과:** implicit update는 빠르지만 상속된 취약점의 78%가 공개 30일 후에도 남았다. base lineage의 EOL로 11%가 막혔고, depth 3 이상에서는 이 비율이 23%였다.
- **제안:** EOL 추적, lineage 관계를 고려한 base 선택, 충분한 테스트, 제한적인 overwrite를 권한다.
- **한 줄 정리:** 패치가 존재하는 것만으로는 부족하며 내 이미지까지 전달되는 경로가 살아 있는지 확인해야 한다.

## 참고 자료

- [논문 원문](https://obj.umiacs.umd.edu/security-paper/docker_patching_sp26.pdf)
- [메릴랜드대 연구 소개 기사](https://cyber.umd.edu/news/story/umd-study-finds-critical-cloud-security-patches-often-never-reach-their-destination)
- [IEEE S&P 학회 안내](https://ieee-security.org/TC/SP-Index.html)
