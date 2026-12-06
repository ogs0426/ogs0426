# 오규석 (Gyu-Seok Oh)

**Senior Backend & Cloud Infrastructure / SRE Engineer (만 9년)**

- **이메일**: ogs0426@gmail.com | **GitHub**: https://github.com/ogs0426 | **거주지**: 서울 강서구
- **경력**: 만 9년 1개월 (2026.12 기준) | **학력**: 경북대학교 소프트웨어학과 졸업 (3.78/4.5) | **자격증**: 정보처리기사 (2016.05)

---

## 핵심 역량 요약 (Executive Summary)

> **저수준 CDN/TLS 솔루션(C++)부터 빅매치 동접 100만 OTT 백엔드, 일간 수천만 건 규모 통신사 메시징 클라우드 인프라(AWS·EKS·Terraform·FinOps·Zero Trust)까지 End-to-End로 설계·운영하는 9년차 시니어 엔지니어입니다.**

- **대규모 서비스 백엔드 개발 및 DB·JVM 성능 최적화**: 동접 약 100만 명 OTT(SPOTV NOW) 백엔드(Spring WebFlux, Node.js, Redis Cluster 구독 오류 1% 미만, API Gateway 부하 70% 감소)와 일간 수천만 건 통신사 메시징 플랫폼(Spring)의 신규 기능 개발·유지보수, DB 부하 쿼리 분석·파라미터 튜닝, `cgroup v2` 기반 JVM Heap/Non-Heap 최적화 및 상용 CDN 캐시 솔루션(C++, OpenSSL TLS/HTTP2, QA 2일 → 6시간 단축) 개발 경력 보유.
- **클라우드 오케스트레이션 및 업그레이드 프로세스 표준화**: 일간 수천만 건·피크 1,000+ TPS 통신사 메시징 환경에서 EKS(`v1.25 → v1.34`) 순차 마이너 업그레이드, Add-on 충돌 정비, AL2023(`cgroup v2`) OS 전환 및 다종 데이터스토어(RDS·Redis·OpenSearch·MySQL) 업그레이드를 **자동화 가능한 정기 유지보수 프로세스로 표준화**. ELB 502·패킷 드랍 분석을 통한 서비스 HA·Health Check 구조 개선 수행.
- **DevOps · IaC · CI/CD 현대화**: Kaniko 루트리스 빌드 전환으로 컨테이너 빌드 루트 권한 취약점 해소, Terraform IaC 및 중앙 k8s 형상관리 일원화로 배포 안정성·추적성 확보. (이전 OTT 환경에서도 CI/CD 완전 자동화 및 LB 무중단 배포 전환으로 **배포 시간 1시간 → 10분 이하** 단축)
- **FinOps 클라우드 비용 최적화**: AI를 통한 비용 분석 기반 컴퓨팅 **약 25% 감축**, S3 수명주기·멀티파트 정리(수백 TB), 시간대별 리소스 사용 패턴 기반 자동 스케줄링, 유휴 자원 회수로 **3개년 기준 기존 대비 AWS 비용 최대 10~20% 절감**. (이전 동남아 4개국 AWS 인프라 비용 **약 30% 절감**)
- **통합 관제 파이프라인 · LLM 운영 자동화 · Zero Trust 보안**: AWS CloudWatch·리눅스 기본 지표와 Datadog·WhaTap·PulseAI·OpenSearch를 연계한 관제·알람 파이프라인 구축 및 데이터스토어(RDS·Redis·OpenSearch·MongoDB) 성능 조정, LLM + Redmine REST API 기반 운영·리포팅 자동화 내재화. AWS WAF·SSM Session Manager(SSH 22 폐쇄)·EFS 22종 암호화 전환으로 **CCE 컴플라이언스 통과 및 보안 침해 사고 0건**.

---

## 보유 기술 스택 (Tech Stack)

| 분류 | 기술 스택 |
| :--- | :--- |
| **Cloud (AWS)** | EKS, EC2, VPC, Direct Connect (DX), ALB/NLB, S3, EFS, Aurora MySQL, RDS Proxy, ElastiCache (Redis, Valkey), OpenSearch, API Gateway, Lambda, WAF, Athena, SSM, Secrets Manager, Route53, EventBridge |
| **Container / DevOps / IaC** | Kubernetes (v1.25~v1.34, Karpenter, vpc-cni, CoreDNS), Docker, Kaniko, Helm, Terraform (IaC), Jenkins, Ansible, Nginx, HAProxy, cgroup v2, Git |
| **Observability / Automation** | Datadog (APM, JVM), AWS CloudWatch, WhaTap, PulseAI, Sumo Logic, OpenSearch Dashboards, Grafana, Python (LLM Pipeline, Webhook, Redmine REST API) |
| **Security & Governance** | AWS WAF, AWS Security Group, OS CCE 취약점 조치, Amazon Linux 2023, In-transit TLS, OpenSSL, DRM / S3 Pre-signed URL, OAuth 2.0 |
| **Backend & Database** | Java, Spring Boot, Spring WebFlux, Node.js (Express), TypeScript, Python, C++, MySQL, MariaDB, PostgreSQL, MongoDB, Redis (Cluster, Pub/Sub), SendBird, BigQuery |

---

## 경력 사항 (총 만 9년 1개월)

### 1. ㈜미디어로그 | 메시징플랫폼개발 · 선임연구원 (Backend & Lead Cloud Infra / SRE)
**2023.09 ~ 재직 중 (3년 4개월)**  
LG유플러스 대용량 메시징 플랫폼(RCS 중계·메시지 허브 등 핵심 3개 서비스, 일간 수천만 건 · 피크 1,000+ TPS)의 Spring 백엔드 개발·성능 튜닝 및 클라우드 인프라 설계·표준화·FinOps·관제·보안 총괄

- **대용량 메시징 백엔드(Spring) 개발 및 DB·JVM 성능 최적화** (`2023.09 ~ 재직 중`, Java / Spring Boot / Aurora MySQL / Datadog APM / cgroup v2): 입사 초기 RCS 중계 서버 신규 기능 개발·유지보수를 시작으로 핵심 3개 서비스 백엔드 운영·최적화 담당. **DB 부하 쿼리 분석**, AL2023(`cgroup v2`) 전환 시 **JVM Heap/Non-Heap 비율 검증·튜닝(OOMKill 방지)** 및 Datadog APM/JVM 트레이스 기반 병목 개선
- **EKS·데이터스토어 업그레이드 표준화, DX 네트워크·HA 및 DB/EFS 전환** (`2024.05 ~ 2026.11`, AWS EKS v1.25→v1.34 / Direct Connect / Karpenter / Aurora MySQL Blue/Green / RDS Proxy / Redis 7 / Valkey / EFS): EKS(메시지 허브 Karpenter·RCS/연동 Managed Node Group 병행, Add-on `resolveConflicts` 사전 검증) 및 다종 데이터스토어(RDS·ElastiCache·자체 Redis Cluster/MySQL·OpenSearch) 업그레이드를 **정기 유지보수 프로세스로 표준화**. **AWS DX BGP 광고 대역·VPC Route Table 매칭 분석**, NAT Gateway 패킷 추적·ELB 502 분석을 통한 **서비스 HA·Health Check 개선**. **Aurora Blue/Green + RDS Proxy** 무중단 수준 스위치오버, 비암호화 **EFS 22종** `rsync` 단계적 암호화 이관, Redis 7 In-transit TLS 및 **Valkey** 전환 PoC 완료
- **CI/CD·Terraform IaC 표준화 및 4대 클라우드 FinOps 비용 최적화** (`2024.06 ~ 2026.09`, Jenkins / Kaniko / Terraform / AWS Cost Explorer / S3 Lifecycle / Lambda): 빌드 보안 강화 및 스크립트 일관화를 위해 12종 이상 분산 서비스의 DinD 빌드를 루트리스 **Kaniko**로 전환(취약점 원천 해소), 중앙 k8s 설정 레포 일원화 및 Ingress·ALB 보안그룹·Private Route53 **Terraform 모듈화**. AI 비용·자원 분석 기반 EKS Worker 노드 Scale-in(메인 8→6·서브 9→7, 컴퓨팅 **약 25% 감축**), S3 90일 만료·멀티파트 7일 자동 삭제(수백 TB), 비상용 시간대별 Lambda 자동 스케줄링·유휴 자원 회수로 **3개년 기준 AWS 비용 최대 10~20% 절감**
- **통합 관제 파이프라인·LLM 운영 자동화 및 엔터프라이즈 보안(WAF/CCE)** (`2024.05 ~ 2026.11`, CloudWatch / Datadog / WhaTap / PulseAI / OpenSearch ISM / Athena / Python LLM·Redmine REST API / AWS WAF / SSM / AL2023): CloudWatch·리눅스 기본 지표 중심의 멀티 툴 연계 통합 관제·알람 파이프라인 구축(오탐 감축·원인 규명 가속), OpenSearch 85% 워터마크 장애 해소 및 **ISM 자동 롤오버**, **RDS·Redis·OpenSearch·MongoDB** 성능 튜닝, **Python + LLM + Redmine REST API** 연동 장애 로그 요약·이슈 정리·주간보고 자동화 내재화. AWS WAF(`CategoryHttpLibrary`·Host 헤더 변조·해외 악성 IP 차단)·보안그룹 정비(**침해 사고 0건**), OS CCE 1~4차 조치·**AL2023 전면 전환**, **SSM Session Manager** 기반 SSH(22) 영구 폐쇄(Zero Trust) 및 Secrets Manager 자동 로테이션 완료(**CCE 통과**)

---

### 2. ㈜에이클라미디어그룹 | 시스템개발파트 · 매니저 (백엔드 / 서버 개발 · AWS 엔지니어링)
**2021.02 ~ 2023.10 (2년 9개월)** *(이직 과정 1개월 중복 입사 포함)*  
**빅매치 기준 동시 접속자 약 100만 명 규모** OTT 플랫폼(SPOTV NOW, 국내·동남아) 백엔드 개발 및 AWS 인프라 엔지니어링

- **AWS 동남아 4개국 서비스 구축 및 비용 최적화** (`2021.09 ~ 2022.03`): 싱가포르·말레이시아·홍콩·필리핀 대상 AWS 인프라 설계·구축 및 Geo-Lock 라우팅 구현. 외부→내부(Private) 트래픽 전면 전환, HA 개선 기반 탄력적 오토스케일링, CDN 캐시 최적화(Origin 접근 절감), RI 구매 계획 수립으로 **AWS 인프라 비용 약 30% 절감**
- **API Gateway 도입 및 서버리스(Lambda) 전환** (`2022.01 ~ 2023.05`): 미사용 API 정리·문서화 및 Edge Cache(GET 캐싱) 적용으로 **백엔드 서비스 서버 트래픽 및 부하 약 70% 감소**, 모놀리식 일부 기능 Lambda 분리
- **CI/CD 완전 자동화 및 LB 기반 무중단 배포 전환** (`2021.11 ~ 2023.09`): Jenkins 파이프라인 정비, DNS 전환 대신 **LB 기반 점검·이중화 배포 시나리오** 도입으로 **배포 소요 시간 약 1시간 → 10분 이하 단축**, Swagger·사내 Wiki(BookStack) 구축
- **통합 구독 관리 모듈 및 결제·외부 제휴 연동** (`2021.05 ~ 2022.12`): Kafka 미도입 환경에서 Cluster Redis 3단계 상태 관리(`대기 → 결제 → 완료`) 기반 구독 트랜잭션 모듈(Node.js) 개발로 **중복 결제·정합성 오류를 전체 결제의 1% 미만으로 억제**. SKT 우주패스(개발·PM 겸임), 네이버 멤버십, 동남아 통신사(TM ARC, Celcom) 구독 연동 및 네이버페이·이니시스 결제 유지보수, **KG모빌리언스 본인인증·결제 모듈 네트워크 분리** 수행
- **대규모 OTT 핵심 백엔드·실시간·미디어·인증 개발** (`2021.02 ~ 2023.09`):
  - **아키텍처·성능**: Spring WebFlux 완전 비동기 VAST 광고 바이패스 프록시(Redis 캐시 매핑, 외부 지연 시 장애 전파 차단), **DB 데이터 모델 정규화·View 구조 개선 및 Redis Pub/Sub 이벤트 구조 전환**
  - **실시간·인증·메시징**: TypeScript·AWS WebSocket 회원 접속 관리 서버(**Room당 동시 접속 500명** 분산 설계, 비동기 MQ 연동), **SendBird 채팅 연동(이벤트 통계·닉네임·금칙어·채팅방 정책)**, OAuth 2.0 인증 서버 구축, FCM 범용 푸시 모듈(BigQuery 집계, 유휴 토큰 정리·Topic 전환)
  - **미디어·검색·CMS**: S3 Pre-signed URL 등 URL 서명 기반 콘텐츠 보안·DRM 정책 개선, CDN 미디어 리사이징 최적화, AWS OpenSearch(은전한닙·BM25 튜닝) 검색 리팩토링 PoC, **Node.js 기반 WebZine 서버·CMS 구축 및 유지보수**

---

### 3. 와인소프트㈜ | 기업부설 연구소 · 주임 (솔루션 / 서버 개발)
**2017.04 ~ 2020.05 (3년 2개월)**  
GS네오텍·롯데·11번가 등 대형 CDN 및 이커머스 고객사용 상용 캐시 서버 솔루션 개발·유지보수

- **HTTPS / TLS 레이어 및 HTTP/2 프로토콜 개발** (`2017.04 ~ 2020.01`, C++ / Linux / OpenSSL): TCP-HTTP 계층 사이 OpenSSL TLS 레이어·HTTP/2 연동 개발. 자사 프레임워크와 OpenSSL 간 Allocator 불일치로 발생한 장기 메모리 누수(Leak) 원인을 심층 디버깅으로 규명·통합 해결하고, **보안 정책 기반 Cipher Suite 업데이트·콘텐츠 암호화·HMAC 검증 기능**을 개발하여 상용 솔루션 안정성·보안성 확보
- **Edge단 동적 미디어 변환 및 고객사 아키텍처 자문** (`2017.04 ~ 2020.01`, C++ / ImageMagick / FFmpeg): 실시간 이미지·미디어 변조 공용 인터페이스 및 복합 변환 템플릿 개발, 이커머스 고객사 캐시 아키텍처 설계 자문
- **모니터링 웹 전환 및 사내 QA 자동화 솔루션 구축** (`2017.07 ~ 2020.05`, C# / Vue.js / Node.js / MongoDB / Postman / Ansible): C# 모니터링 도구의 Vue.js 웹 전환·Grafana 연동, **Avalanche·Ixia 계측기 기반 트래픽 부하 테스트** 및 Ansible·Swagger·Postman 기반 기능/Long-Run 테스트 자동화 구축으로 **릴리즈 전 수동 QA 소요 시간 2일 → 6시간(약 75% 단축)**
- **AWS S3 원본 통신 연동 및 고객사 맞춤형 미들웨어 구축** (`2019.05 ~ 2020.05`, Spring / Node.js / Nginx / HAProxy)

---

## 학력 및 자격

- **경북대학교** 소프트웨어학과 학사 졸업 (`2011.02 ~ 2017.02`, 학점 `3.78 / 4.5`)
- **정보처리기사** 최종합격 (한국산업인력공단, `2016.05`)

---

## 자기소개서

### “솔직한 소통과 끝까지 책임지는 안정적 엔지니어링”
저는 솔직한 의견 공유와 포용력 있는 협업을 바탕으로, 맡은 시스템과 약속을 끝까지 책임지는 엔지니어입니다. 9년간 CDN 솔루션, 동접 100만 명 규모 OTT 플랫폼, 일간 수천만 건의 통신사 메시징 플랫폼을 거치며 기술만큼 중요한 것이 이해관계자 간의 투명한 소통임을 체감했습니다. 현재 선임연구원으로서 3개 핵심 메시징 서비스의 백엔드 운영·성능 최적화와 클라우드 인프라를 함께 총괄하며 개발·보안·외부 통신사 간 기술 조율과 장애 회고(Post-mortem), 온보딩을 주도하고 있습니다. 특히 단순히 인프라나 애플리케이션 한쪽에만 머무르지 않고 양쪽 구조를 모두 깊이 이해하고 있어, 경계 영역에서 발생하는 복합 장애의 트러블슈팅과 유관 부서 간 협업을 빠르고 원활하게 이끌어 낼 수 있었습니다. EKS 순차 업그레이드와 다종 데이터스토어 업그레이드를 정기 유지보수 프로세스로 정착시키고, Aurora MySQL Blue/Green 전환 및 EFS 22종 암호화 마이그레이션을 서비스 체감 중단 없이 완수해 온 원동력은 철저한 사전 검증과 약속을 지키는 책임감에 있습니다.

### “기술에 대한 즐거움을 깊이 있는 문제 해결력으로”
‘재미가 있을 테니까’라는 순수한 흥미로 시작한 소프트웨어의 길은 이제 어떤 기술적 난제 앞에서도 근본 원인을 파고드는 엔지니어링 역량으로 자리 잡았습니다. 첫 직장에서 OpenSSL과 사내 프레임워크 간 Allocator 불일치로 발생한 장기 메모리 누수를 끝까지 추적해 해결한 경험은 제 문제 해결 방식의 기준이 되었습니다. 이후 OTT 환경에서 Kafka 없이 Cluster Redis 기반 3단계 구독 트랜잭션 구조를 설계해 중복 결제 오류를 1% 미만으로 억제했고, 최근에는 ELB 502·패킷 드랍과 개발단 네트워크 이슈를 분석해 서비스 HA 및 Health Check 구조를 개선했으며 AL2023로의 OS 전환 시 JVM 메모리 전체 검증·튜닝과 Valkey 전환 PoC까지 수행했습니다. 기술의 변화를 즐기는 태도를 유지하되, 검증된 근거와 데이터로 시스템의 안정성을 증명하는 시니어로 성장해 왔습니다.

### “늘 더 나은 업무 환경과 지속 가능한 시스템을 설계합니다”
반복적이고 비효율적인 업무를 그대로 두지 않고 구조적으로 개선하는 것은 9년간 변함없는 저의 일하는 방식입니다. 솔루션 시절 수동 QA를 자동화해 2일 걸리던 검증을 6시간으로 줄였고, OTT 서비스에서는 Jenkins CI/CD 완전 자동화와 LB 기반 무중단 배포를 정착시켜 배포 시간을 1시간에서 10분 이하로 단축했습니다. 현재 조직에서는 Kaniko 루트리스 빌드와 Terraform IaC 도입으로 컨테이너 빌드 취약점 해소 및 인프라 형상관리 표준화를 이끌었으며, AI를 통한 비용 분석과 시간대별 리소스 스케줄링 등 4대 FinOps 전략으로 3개년 기준 AWS 비용을 최대 10~20% 절감했습니다. 나아가 CloudWatch·리눅스 기본 지표와 Datadog·WhaTap·PulseAI·OpenSearch를 연계한 통합 관제 파이프라인과 LLM·Redmine REST API 기반 운영 자동화를 내재화하여, 동료들이 반복 작업에서 벗어나 본질적인 가치 창출에 집중할 수 있는 환경을 만들고 있습니다.

### “모두의 일에 흥미를 갖고, 팀과 함께 더 나은 길을 만듭니다”
초년차 시절에는 좋은 코드만이 전부라고 생각했지만, 현장에서 다양한 직군의 동료들과 호흡하며 네트워크, 백엔드, 클라우드, 보안(WAF/CCE/Zero Trust), 비용, 비즈니스 정책까지 시야를 넓혀 왔습니다. “모두의 일에 흥미를 가지고 있다”는 저의 태도는 이제 서로 다른 영역을 연결하고 팀 전체의 기술적 방향을 함께 설계하는 시니어의 강점이 되었습니다. 그동안 쌓아온 End-to-End 경험과 표준화·자동화 노하우를 바탕으로, 앞으로도 서비스의 신뢰도를 높이고 동료들과 함께 더 나은 길을 이끌어 가는 엔지니어가 되겠습니다.
