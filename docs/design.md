# 쇼핑몰 주문 웹 서비스 — AWS 단계별 설계 초안

- 리전: 서울 (ap-northeast-2)
- 범위: 상품 조회·장바구니·주문 처리 웹 서비스의 웹/애플리케이션, 관계형 DB, CDN·캐시 및 주문 후속 작업 계층
- 전제: 사용자 수는 설계 단계의 구분이며 동시 접속자 수나 RPS를 확정하지 않는다. 실제 인스턴스 크기와 목표 용량은 부하 테스트로 결정한다.
- AZ A/B는 서로 다른 가용영역을 뜻하는 논리적 명칭이다. RDS는 MySQL 계열의 DB 인스턴스를 가정한다. 결제 외부 연동, 별도 DNS 설계, Kubernetes는 이번 초안 범위에서 제외한다. 1만~10만 단계부터 CDN·캐시를 추가한다.

## 1. 사용자 1명 단계 — 최소 구성

### 1.1 병목과 장애 범위

| 구성 | 병목 | 장애 범위 |
| --- | --- | --- |
| EC2 웹 서버 1대 | CPU, 메모리, 네트워크, 애플리케이션 스레드 | 인스턴스 장애 또는 재부팅 시 전체 웹 서비스 중단 |
| RDS Single-AZ 1대 | DB CPU, I/O, 연결 수, 주문 트랜잭션 잠금 | DB 장애 시 상품·주문 등 DB 의존 기능 중단 |
| AZ A | 웹과 DB가 같은 AZ에 집중 | AZ 장애 시 전체 서비스 중단 |

EC2와 RDS 주 DB가 각각 단일 장애점(SPOF)이다. RDS 자동 백업은 복구 수단이며 즉시 장애 조치를 제공하는 대기 DB가 아니다.

### 1.2 AWS 구성

- 서울 리전 VPC 1개, AZ A/B에 서브넷을 구성한다.
- AZ A 퍼블릭 서브넷에 EC2 1대(웹 및 주문 애플리케이션)를 배치한다. 인터넷 게이트웨이와 퍼블릭 IPv4(고정 주소가 필요하면 Elastic IP)를 이용해 HTTPS를 제공한다.
- AZ A 프라이빗 DB 서브넷에 RDS Single-AZ 1대를 배치하고 퍼블릭 접근을 비활성화한다.
- AZ B에도 프라이빗 DB 서브넷을 마련하여 2개 AZ를 포함하는 RDS DB 서브넷 그룹을 구성한다. 이 단계에서 AZ B에는 실행 중인 DB나 웹 서버가 없다.
- 보안 그룹: EC2는 외부 HTTPS(443)만 서비스용으로 허용하고, RDS는 EC2 보안 그룹에서 오는 DB 포트(예: MySQL 3306)만 허용한다. 관리 접속은 SSM 등으로 제한하고 인터넷에 SSH를 열지 않는다.
- RDS 자동 백업, CloudWatch 기본 지표/로그, EC2 OS 보안 패치 및 TLS 인증서 관리를 구성한다.

### 1.3 좋아지는 기둥과 비용·운영 부담

| AWS Well-Architected 기둥 | 개선 또는 한계 | 비용·운영 부담 |
| --- | --- | --- |
| 비용 최적화 | 작은 규모로 시작, 과도한 이중화 방지 | EC2/EBS, RDS/스토리지, 퍼블릭 IPv4, 백업·로그·전송 비용 |
| 운영 우수성 | 구성 요소가 적어 배포와 점검이 단순 | EC2 패치, 인증서, 백업 복구 검증 및 장애 대응 필요 |
| 보안 | DB를 비공개 서브넷에 격리 | 보안 그룹, IAM, 비밀정보 및 TLS 관리 필요 |
| 안정성 | DB 백업으로 데이터 복구 기반 확보 | 웹·DB·AZ 단일 장애점 잔존 |
| 성능 효율성 | 소규모 트래픽에 맞춰 자원 선택 가능 | 트래픽 증가 시 단일 EC2/DB의 한계 |
| 지속 가능성 | 불필요한 유휴 인스턴스 최소화 | 자원 사용률 측정 및 크기 조정 필요 |

### 1.4 Mermaid 도식

```mermaid
flowchart LR
    U["사용자"]
    subgraph REG1["AWS 서울 리전 (ap-northeast-2)"]
        subgraph VPC1["VPC"]
            IGW1["Internet Gateway"]
            subgraph AZ1A["가용영역 A"]
                subgraph PUB1A["퍼블릭 서브넷 A"]
                    WEB1["EC2 웹 서버"]
                end
                subgraph DB1A["프라이빗 DB 서브넷 A"]
                    RDS1["RDS Single-AZ 주 DB"]
                end
            end
            subgraph AZ1B["가용영역 B"]
                subgraph DB1B["프라이빗 DB 서브넷 B"]
                    EMPTY1["DB 서브넷 그룹용 (미배치)"]
                end
            end
        end
    end
    U -->|"HTTPS 요청"| IGW1
    IGW1 -->|"HTTPS 전달"| WEB1
    WEB1 -->|"SQL 읽기·쓰기"| RDS1
```

### 1.5 draw.io AWS 공식 아이콘 고도화 메모

AWS Cloud > 서울 리전 > VPC > AZ A/B > 퍼블릭 A·프라이빗 DB A/B 서브넷 경계; 사용자, Internet Gateway, EC2 1대, RDS Single-AZ 1대, 비어 있는 DB 서브넷 B, 보안 그룹 및 DB 서브넷 그룹을 표시한다.

## 2. 사용자 1,000명 단계 — 다중 AZ 고가용성 구성

### 2.1 병목과 장애 범위

| 구성 | 병목/잔여 위험 | 장애 범위 |
| --- | --- | --- |
| ALB | 요청량, 대상의 처리 능력, 서비스 할당량 | 관리형 다중 AZ 구성으로 단일 ALB 노드 장애 영향 완화; 설정 오류는 전체 서비스에 영향 |
| EC2 웹 서버 A/B | CPU, 메모리, 스레드, DB 연결 풀 | 한 대 장애 시 정상 대상으로 우회; 남은 서버 용량 부족 시 지연·오류 발생 가능 |
| RDS Multi-AZ 주 DB | 쓰기 처리량, I/O, 연결 수, 잠금 | 주 DB 장애 시 자동 장애 조치; 전환 중 DB 연결 및 주문 처리 일시 중단 가능 |
| AZ A 또는 B | AZ 단위 장애 | 정상 AZ 웹 서버로 우회하고 필요 시 DB 장애 조치; 정상 AZ의 처리 용량이 충분해야 함 |
| 서울 리전 / 공통 애플리케이션 | 리전 장애, 공통 버그, 잘못된 배포 | 두 AZ가 함께 영향을 받을 수 있음; 멀티 리전 DR은 미구성 |

Multi-AZ RDS DB 인스턴스의 대기 DB는 읽기 분산용이 아니다. DB의 정상 운영 시 읽기·쓰기는 주 DB 한 곳에 집중되므로 DB 성능 병목은 남는다.

### 2.2 바꿀 AWS 구성

| 항목 | 1명 단계 | 1,000명 단계 |
| --- | --- | --- |
| 진입점 | 퍼블릭 EC2 직접 접근 | 인터넷 공개 ALB 1개, AZ A/B 퍼블릭 서브넷에 걸쳐 구성 |
| 웹 계층 | EC2 1대 | AZ A/B 프라이빗 앱 서브넷에 EC2 각 1대, ALB 대상 그룹에 등록 |
| DB 계층 | RDS Single-AZ | RDS Multi-AZ DB 인스턴스(주 DB A + 대기 DB B) |
| 네트워크 | 퍼블릭 웹 + 프라이빗 DB | AZ마다 퍼블릭 ALB·프라이빗 앱·프라이빗 DB 서브넷 분리 |
| 상태 관리 | 단일 서버에 상태를 둘 수 있음 | 웹 서버 무상태화, 세션은 공유 저장소 또는 적절한 인증 방식으로 관리 |

- ALB HTTPS 리스너(ACM 인증서)에서 TLS를 종료하고, 헬스 체크를 통해 정상 웹 서버로 요청을 분산한다. ALB에서 웹 서버로는 HTTP를 사용한다고 가정하며 내부 암호화가 필요하면 HTTPS를 사용한다.
- EC2에는 퍼블릭 IP를 부여하지 않는다. ALB 보안 그룹은 인터넷의 443, 웹 보안 그룹은 ALB 보안 그룹의 앱 포트만, DB 보안 그룹은 웹 보안 그룹의 DB 포트만 허용한다.
- 프라이빗 EC2의 업데이트와 외부 통신은 필요에 따라 AZ별 NAT Gateway 또는 필요한 VPC 엔드포인트 등을 설계한다. 단일 NAT 공유로 새로운 AZ 단일 장애점을 만들지 않도록 한다. 해당 보조 경로는 요청 흐름 도식에서 생략한다.
- 두 웹 서버는 동일한 RDS DB 인스턴스 엔드포인트를 사용한다. RDS가 주 DB와 대기 DB 간 동기 복제 및 장애 조치를 관리한다. 장애 조치 후 애플리케이션은 기존 엔드포인트로 다시 연결해야 한다.
- 주문 요청 재시도에 대비해 멱등성 키/중복 방지, DB 트랜잭션, 연결 재시도 및 타임아웃을 적용한다. 웹 서버 간 로컬 세션·파일 의존을 제거한다.
- 초기 EC2 2대로 시작하고 필요하면 Auto Scaling Group(최소 2대, 최대 수량은 부하 테스트로 결정)을 적용한다. CloudWatch의 ALB 응답 시간/5xx, 정상 대상 수, EC2 CPU·메모리(에이전트 필요), RDS 연결 수·CPU·I/O를 관찰한다.

### 2.3 좋아지는 기둥과 비용·운영 부담

| AWS Well-Architected 기둥 | 개선 효과 | 추가 비용·운영 부담 |
| --- | --- | --- |
| 안정성 | 웹 서버/AZ 단일 장애 대응 및 DB 자동 장애 조치 | 장애 조치·복구 테스트, 정상 AZ의 여유 용량 확보 |
| 성능 효율성 | ALB로 웹 요청 분산, 수평 확장 기반 마련 | EC2/EBS 추가, ALB 시간·LCU 비용; DB 쓰기 병목은 잔존 |
| 보안 | 웹/DB를 모두 프라이빗 서브넷으로 격리 | 계층별 보안 그룹, IAM, TLS, 비밀정보 및 네트워크 관리 |
| 운영 우수성 | 헬스 체크, 지표, 장애 감지와 표준화된 배포 | 다중 서버 패치, 설정 일관성, 알람과 로그 운영 |
| 비용 최적화 | 부하에 맞춘 수평 확장 가능 | RDS 대기 인스턴스 및 스토리지, NAT/엔드포인트 선택 비용, 데이터 전송·로그 등 증가 |
| 지속 가능성 | 부하에 맞춰 용량 조정 가능 | 고가용성을 위한 여유 자원과 대기 DB의 상시 소비 증가 |

실제 월 비용은 서울 리전의 인스턴스 유형, 사용 시간, DB 엔진/스토리지, ALB LCU, 네트워크 사용량이 확정된 후 AWS Pricing Calculator로 산정한다. 사용자 1,000명이라는 수치만으로 서버 2대의 성능이나 비용을 보장할 수 없다.

### 2.4 Mermaid 도식

```mermaid
flowchart LR
    U["사용자"]
    subgraph REG2["AWS 서울 리전 (ap-northeast-2)"]
        subgraph VPC2["VPC"]
            IGW2["Internet Gateway"]
            subgraph AZ2A["가용영역 A"]
                subgraph PUB2A["퍼블릭 서브넷 A"]
                    ALBA["ALB 노드 A"]
                end
                subgraph APP2A["프라이빗 앱 서브넷 A"]
                    WEBA["EC2 웹 서버 A"]
                end
                subgraph DB2A["프라이빗 DB 서브넷 A"]
                    PRIMARY["RDS 주 DB"]
                end
            end
            subgraph AZ2B["가용영역 B"]
                subgraph PUB2B["퍼블릭 서브넷 B"]
                    ALBB["ALB 노드 B"]
                end
                subgraph APP2B["프라이빗 앱 서브넷 B"]
                    WEBB["EC2 웹 서버 B"]
                end
                subgraph DB2B["프라이빗 DB 서브넷 B"]
                    STANDBY["RDS 대기 DB"]
                end
            end
        end
    end
    U -->|"HTTPS 요청"| IGW2
    IGW2 -->|"HTTPS 전달"| ALBA
    IGW2 -->|"HTTPS 전달"| ALBB
    ALBA -->|"HTTP 트래픽 분산"| WEBA
    ALBA -->|"HTTP 트래픽 분산"| WEBB
    ALBB -->|"HTTP 트래픽 분산"| WEBA
    ALBB -->|"HTTP 트래픽 분산"| WEBB
    WEBA -->|"SQL 읽기·쓰기 (RDS 엔드포인트)"| PRIMARY
    WEBB -->|"SQL 읽기·쓰기 (RDS 엔드포인트)"| PRIMARY
    PRIMARY -.->|"동기 복제"| STANDBY
```

ALB 노드 A/B는 별도 ALB 2개가 아니라 하나의 관리형 ALB가 두 AZ에 걸쳐 제공되는 모습을 표현한다. 각 노드에서 두 웹 서버로 향하는 연결은 정상 대상에 대한 교차 AZ 분산을 나타낸다. RDS 주/대기 위치는 정상 상태의 예시이며 장애 조치 시 역할이 바뀔 수 있다. 대기 DB에는 애플리케이션 읽기·쓰기 화살표를 연결하지 않는다. 화살표는 논리적인 요청 흐름이며 실제 DNS 응답 및 라우팅 경로를 모두 표시한 것은 아니다.

### 2.5 draw.io AWS 공식 아이콘 고도화 메모

AWS Cloud > 서울 리전 > VPC > AZ A/B > 각 AZ의 퍼블릭 ALB·프라이빗 앱·프라이빗 DB 서브넷 경계; 사용자, Internet Gateway, 두 퍼블릭 서브넷에 걸친 ALB 1개, EC2 웹 서버 A/B, RDS 주 DB/대기 DB, 동기 복제 점선, 보안 그룹, DB 서브넷 그룹(및 필요 시 ASG·NAT Gateway·VPC 엔드포인트)을 표시한다.

## 3. 사용자 1만~10만 명 단계 — 읽기 분산 및 캐싱

### 3.1 병목과 장애 범위

| 구성 | 병목 | 장애 범위 |
| --- | --- | --- |
| RDS 주 DB | 상품 반복 조회와 주문 쓰기가 동일 DB의 CPU·I/O·연결을 경쟁 | 주 DB 장애 시 주문 및 최신 데이터 조회가 일시 중단 |
| EC2/ALB | 이미지·CSS·JS 전송과 동적 요청이 자원을 경쟁 | 웹 계층 포화 시 응답 지연 및 5xx 증가 |
| 읽기 복제본 | 복제 지연, 읽기 처리량 한계 | 복제본 장애 시 일부 상품 조회 저하; 제한된 주 DB 우회 필요 |
| ElastiCache | 메모리 부족, hot key, 캐시 미스 폭증 | 캐시 장애·만료 집중 시 DB에 부하 전파 |
| CloudFront/S3 | 캐시 미스·원본 오류 | 미캐시 정적 파일 제공 실패 가능 |

### 3.2 바꿀 AWS 구성

- 기존 다중 AZ ALB, 프라이빗 EC2 A/B, RDS Multi-AZ DB 인스턴스(주 DB A·대기 DB B)를 유지한다.
- RDS 읽기 복제본을 별도로 AZ B에 추가한다. 주 DB에서 비동기 복제하며 상품 목록·상세 등 지연 허용 조회를 애플리케이션에서 읽기 전용 엔드포인트로 분기한다. 주문·재고 확정, 결제 상태, 주문 직후 조회는 주 DB를 사용한다. ReplicaLag와 연결 수를 감시하고 복제본 장애/지연 시 제한적 우회, 요청 제한 또는 저하 응답을 적용한다.
- CloudFront에 S3 REST 버킷 원본과 ALB 원본을 등록한다. /static/* 등 정적 경로는 S3에, 주문/API 등 동적 경로는 ALB에 전달한다. 정적 파일은 버전 파일명·TTL을 적용하며 S3 Block Public Access와 OAC로 직접 접근을 제한한다. 동적 경로는 캐싱을 끄고 필요한 헤더·쿠키·쿼리를 전달한다. ALB 원본 직접 접근 제한(CloudFront origin-facing 관리형 프리픽스 목록 및 비밀 헤더 검증 등)을 구성한다.
- ElastiCache(Valkey 또는 Redis OSS 호환, 이 설계는 노드 기반 복제 그룹)를 프라이빗 캐시 서브넷 A/B에 배치하고 Multi-AZ 자동 장애 조치를 활성화한다. 상품 반복 조회는 cache-aside 방식(캐시 적중 시 응답, 미스 시 읽기 복제본 조회 후 저장)으로 처리한다.
- 상품 갱신 커밋 이후 관련 캐시를 무효화한다. 복제 지연 때문에 오래된 데이터가 다시 캐시에 저장되는 상황에 대비해 최신성이 필요한 조회는 주 DB를 사용하고 TTL·버전 검증을 적용한다. TTL 분산, 동시 갱신 제한, DB 우회 부하 제한을 적용한다. 캐시는 주문·재고의 원본 데이터 저장소가 아니다.

### 3.3 좋아지는 기둥과 비용·운영 부담

| AWS Well-Architected 기둥 | 개선 효과 | 추가 비용·운영 부담 |
| --- | --- | --- |
| 성능 효율성 | CDN·캐시 적중으로 응답 지연 및 DB 조회 감소; 읽기 처리량 확장 | 읽기 복제본 크기, 캐시 용량 및 TTL 튜닝 |
| 안정성 | 읽기와 쓰기 부하 분리, 캐시 다중 AZ 장애 조치 | 복제 지연·캐시 장애 및 원본 장애 대응 |
| 보안 | S3 비공개 원본, 캐시 접근 제한 및 TLS | OAC·버킷 정책·원본 접근 제어·캐시 인증 관리 |
| 운영 우수성 | 캐시 적중률, ReplicaLag 등 관측 범위 확장 | 분기 로직·캐시 정합성·모니터링 추가 |
| 비용 최적화 | EC2와 DB의 중복 작업 감소 가능 | CloudFront 요청·전송, S3 저장·요청, RDS 복제본, ElastiCache 노드 비용 증가 |
| 지속 가능성 | 반복 요청의 원본 연산 감소 | 유휴 복제본·캐시 노드 자원 사용량 관리 |

### 3.4 Mermaid 도식

```mermaid
flowchart LR
    U["사용자"]
    CF["CloudFront"]
    subgraph CLOUD["AWS Cloud"]
        subgraph REG["서울 리전 (ap-northeast-2)"]
            S3["S3 정적 파일 원본"]
            
            subgraph VPC["VPC"]
                IGW["Internet Gateway"]
                subgraph AZA["가용영역 A"]
                    subgraph PA["퍼블릭 서브넷 A"]
                        ALBA["ALB 노드 A"]
                    end
                    subgraph AA["프라이빗 앱 서브넷 A"]
                        WA["EC2 웹 서버 A"]
                    end
                    subgraph CA["프라이빗 캐시 서브넷 A"]
                        CP["ElastiCache 주 노드"]
                    end
                    subgraph DA["프라이빗 DB 서브넷 A"]
                        P["RDS 주 DB"]
                    end
                end
                subgraph AZB["가용영역 B"]
                    subgraph PB["퍼블릭 서브넷 B"]
                        ALBB["ALB 노드 B"]
                    end
                    subgraph AB["프라이빗 앱 서브넷 B"]
                        WB["EC2 웹 서버 B"]
                    end
                    subgraph CB["프라이빗 캐시 서브넷 B"]
                        CS["ElastiCache 복제 노드"]
                    end
                    subgraph DB["프라이빗 DB 서브넷 B"]
                        S["RDS 대기 DB"]
                        R["RDS 읽기 복제본"]
                    end
                end
            end
        end
    end
    U -->|"HTTPS 요청"| CF
    CF -->|"정적 파일 원본 요청 · 캐시 미스"| S3
    CF -->|"동적 HTTPS 원본 요청"| IGW
    IGW -->|"HTTPS 전달"| ALBA
    IGW -->|"HTTPS 전달"| ALBB
    ALBA -->|"HTTP 트래픽 분산"| WA
    ALBA -->|"HTTP 트래픽 분산"| WB
    ALBB -->|"HTTP 트래픽 분산"| WA
    ALBB -->|"HTTP 트래픽 분산"| WB
    WA -->|"캐시 조회·저장·무효화"| CP
    WB -->|"캐시 조회·저장·무효화"| CP
    CP -.->|"캐시 비동기 복제"| CS
    WA -->|"주문 쓰기·최신 읽기"| P
    WB -->|"주문 쓰기·최신 읽기"| P
    WA -->|"상품 읽기 · 캐시 미스"| R
    WB -->|"상품 읽기 · 캐시 미스"| R
    P -.->|"동기 복제"| S
    P -.->|"비동기 복제"| R
```

CloudFront는 글로벌 엣지 서비스(리전 밖), S3는 서울 리전 내 VPC 밖에 위치한다. ALB 노드 A/B는 하나의 ALB를 표현한다. RDS 대기 DB는 정상 상태에서 애플리케이션 요청을 받지 않는다. 읽기 복제본은 별도 엔드포인트를 사용한다. 화살표는 논리적 요청 흐름이며 응답·제어 네트워크 경로는 일부 생략한다. 캐시 복제 노드는 장애 조치용으로 사용하며 앱은 캐시 주 엔드포인트에 접속한다.

### 3.5 draw.io AWS 공식 아이콘 고도화 메모

AWS Cloud > 서울 리전 > VPC > AZ A/B > 퍼블릭 ALB·프라이빗 앱/캐시/DB 서브넷; 리전 밖 CloudFront, 리전 내 VPC 밖 S3, Internet Gateway, ALB, EC2 A/B, ElastiCache 주/복제 노드, RDS 주/대기/읽기 복제본 및 복제 방식별 점선.

## 4. 사용자 50만 명 단계 — EC2 Auto Scaling

### 4.1 병목과 장애 범위

| 구성 | 병목 | 장애 범위 |
| --- | --- | --- |
| 고정 EC2 2대 | 피크 시 CPU·스레드·연결 포화, 비피크 유휴 | 서버 과부하 또는 AZ 장애 시 정상 서버에 부하 집중 |
| Auto Scaling | 인스턴스 시작·앱 초기화 지연, 최대 용량 및 할당량 | 급격한 요청 증가 시 확장 완료 전 오류 가능 |
| RDS 주 DB | EC2 수 증가에 따라 DB 연결·쓰기 경합 증가 | 웹 확장만으로 해결되지 않으며 DB 포화 시 주문 지연 |
| 캐시/읽기 복제본 | 미스 증가 및 연결 폭증 | 읽기 계층 장애 시 주 DB 과부하 위험 |

### 4.2 바꿀 AWS 구성

- 앞 단계 CloudFront, S3, ALB, RDS Multi-AZ 및 읽기 복제본, ElastiCache를 유지한다.
- AZ A/B의 프라이빗 앱 서브넷에 걸친 단일 EC2 Auto Scaling Group(ASG)을 만들고 Launch Template과 ALB 대상 그룹을 연결한다. 최소 2대, 초기 희망 용량 2대는 예시이며 정상 AZ 단독 운영 용량, 최대 용량 및 목표값은 부하 테스트로 확정한다.
- ALBRequestCountPerTarget 기반 target tracking을 주 정책으로 사용하고 CPU, p95, 5xx, DB 연결 수를 함께 관찰한다. 인스턴스 warmup, ELB 헬스 체크, scale-in 시 연결 드레이닝, 배포 시 instance refresh를 설정한다.
- 세션과 파일을 EC2 로컬에 저장하지 않는다. 세션 공유가 필요하면 상품 캐시와 격리된 저장소를 별도 검토한다. EC2별 커넥션 풀 상한 및 전체 DB 연결 예산을 정하고 필요 시 RDS Proxy를 검토한다.
- ASG는 한 AZ 장애 시 정상 AZ에 인스턴스를 보충할 수 있도록 서브넷 IP, EC2 할당량, 최대 용량 및 여유 자원을 확보한다. 스케일링 실패와 정상 대상 부족에 대한 알람을 둔다.

### 4.3 좋아지는 기둥과 비용·운영 부담

| AWS Well-Architected 기둥 | 개선 효과 | 추가 비용·운영 부담 |
| --- | --- | --- |
| 성능 효율성 | 수요에 따라 웹 처리 용량 수평 확장 | 확장 반응 시간, 지표 목표 및 DB 부하 검증 |
| 안정성 | 비정상 EC2 자동 교체 및 AZ 분산 | 헬스 체크·드레이닝·장애 부하 테스트 |
| 비용 최적화 | 저부하 시 불필요한 웹 인스턴스 축소 | 피크 EC2/EBS·ALB LCU·전송 비용 증가 가능; ASG 자체 추가 요금 없음 |
| 운영 우수성 | 템플릿 기반 배포 및 교체 자동화 | AMI 패치, 템플릿 버전, 스케일링 및 배포 정책 운영 |
| 보안 | 동일한 이미지·IAM·보안 그룹 적용 | 이미지 취약점과 IAM 최소 권한 검증 |
| 지속 가능성 | 수요에 비례한 컴퓨팅 사용 | 최소 여유 용량과 유휴 리소스 균형 조정 |

### 4.4 Mermaid 도식

```mermaid
flowchart LR
    U["사용자"]
    CF["CloudFront"]
    subgraph CLOUD["AWS Cloud"]
        subgraph REG["서울 리전 (ap-northeast-2)"]
            S3["S3 정적 파일 원본"]
            ASG["EC2 Auto Scaling Group · AZ A/B"]
            CW["CloudWatch · 대상당 요청 수"]
            subgraph VPC["VPC"]
                IGW["Internet Gateway"]
                subgraph AZA["가용영역 A"]
                    subgraph PA["퍼블릭 서브넷 A"]
                        ALBA["ALB 노드 A"]
                    end
                    subgraph AA["프라이빗 앱 서브넷 A"]
                        WA["EC2 웹 서버 그룹 A"]
                    end
                    subgraph CA["프라이빗 캐시 서브넷 A"]
                        CP["ElastiCache 주 노드"]
                    end
                    subgraph DA["프라이빗 DB 서브넷 A"]
                        P["RDS 주 DB"]
                    end
                end
                subgraph AZB["가용영역 B"]
                    subgraph PB["퍼블릭 서브넷 B"]
                        ALBB["ALB 노드 B"]
                    end
                    subgraph AB["프라이빗 앱 서브넷 B"]
                        WB["EC2 웹 서버 그룹 B"]
                    end
                    subgraph CB["프라이빗 캐시 서브넷 B"]
                        CS["ElastiCache 복제 노드"]
                    end
                    subgraph DB["프라이빗 DB 서브넷 B"]
                        S["RDS 대기 DB"]
                        R["RDS 읽기 복제본"]
                    end
                end
            end
        end
    end
    U -->|"HTTPS 요청"| CF
    CF -->|"정적 파일 원본 요청 · 캐시 미스"| S3
    CF -->|"동적 HTTPS 원본 요청"| IGW
    IGW -->|"HTTPS 전달"| ALBA
    IGW -->|"HTTPS 전달"| ALBB
    ALBA -->|"HTTP 트래픽 분산"| WA
    ALBA -->|"HTTP 트래픽 분산"| WB
    ALBB -->|"HTTP 트래픽 분산"| WA
    ALBB -->|"HTTP 트래픽 분산"| WB
    WA -->|"캐시 조회·저장·무효화"| CP
    WB -->|"캐시 조회·저장·무효화"| CP
    CP -.->|"캐시 비동기 복제"| CS
    WA -->|"주문 쓰기·최신 읽기"| P
    WB -->|"주문 쓰기·최신 읽기"| P
    WA -->|"상품 읽기 · 캐시 미스"| R
    WB -->|"상품 읽기 · 캐시 미스"| R
    P -.->|"동기 복제"| S
    P -.->|"비동기 복제"| R
    ALBA -->|"요청 수 지표"| CW
    ALBB -->|"요청 수 지표"| CW
    CW -->|"스케일링 정책 지표"| ASG
    ASG -->|"인스턴스 증감·교체"| WA
    ASG -->|"인스턴스 증감·교체"| WB
```

CloudFront는 글로벌 엣지 서비스(리전 밖), S3는 서울 리전 내 VPC 밖에 위치한다. ALB 노드 A/B는 하나의 ALB를 표현한다. RDS 대기 DB는 정상 상태에서 애플리케이션 요청을 받지 않는다. 읽기 복제본은 별도 엔드포인트를 사용한다. 화살표는 논리적 요청 흐름이며 응답·제어 네트워크 경로는 일부 생략한다. ASG와 CloudWatch는 리전 수준 관리형 제어 구성요소이며 ASG는 두 AZ의 EC2를 하나의 그룹으로 관리한다. ALB 지표 경로는 제어 흐름이다.

### 4.5 draw.io AWS 공식 아이콘 고도화 메모

AWS Cloud > 서울 리전 > VPC > AZ A/B > 퍼블릭 ALB·프라이빗 앱/캐시/DB 서브넷; CloudFront, S3, IGW, ALB, 두 AZ를 포괄하는 ASG 및 EC2 그룹, CloudWatch, ElastiCache 주/복제, RDS 주/대기/읽기 복제본.

## 5. 사용자 100만 명 단계 — 주문 후속 작업 비동기 처리

### 5.1 병목과 장애 범위

| 구성 | 병목 | 장애 범위 |
| --- | --- | --- |
| 동기 주문 후속 작업 | 알림·영수증 생성 등으로 요청 스레드 및 응답 시간 증가 | 후속 시스템 장애가 주문 API로 전파 |
| SQS | 발행 오류, 대기 메시지 적체, 메시지 중복·순서 변동 | 주문 확정 후 후속 작업 지연; 미발행 이벤트 복구 필요 |
| Lambda | 동시성 제한, 처리 시간, 하위 시스템 처리량 | 소비 지연·재시도·DLQ 적체; 제한하지 않으면 DB 부하 유발 |
| RDS 주 DB | 주문·재고 쓰기 및 후속 상태 갱신 경합 | 주 DB 장애 시 신규 주문 확정 일시 중단; 비동기화가 쓰기 병목을 제거하지 않음 |
| 리전/공통 설정 | 단일 서울 리전, 공통 배포·설정 오류 | 리전 장애 및 공통 장애 영향은 여전히 존재 |

### 5.2 바꿀 AWS 구성

- 앞 단계의 CDN·정적 원본·ALB·EC2 ASG·캐시·RDS Multi-AZ·읽기 복제본을 모두 유지한다.
- 주문 생성, 재고 확정 등 핵심 트랜잭션은 RDS 주 DB에서 동기적으로 처리한다. 같은 트랜잭션에서 Outbox 이벤트 레코드를 저장한 뒤 주문 접수 결과를 응답한다. 알림·영수증 생성·주문 후속 상태 기록은 비동기화한다.
- EC2 내 Outbox 발행 작업자가 커밋된 이벤트를 읽어 SQS Standard Queue에 발행하고 성공 후 발행 상태를 기록한다. 다중 인스턴스의 동시 처리 제어와 재시도, 미발행 이벤트 모니터링을 적용한다. DB와 SQS 간 원자적 커밋을 가정하지 않으며 발행 중복을 허용하되 이벤트 ID로 멱등 처리한다.
- Lambda의 SQS 이벤트 소스 매핑이 대기열을 폴링하고 메시지 배치를 전달한다. 주문 후속 작업은 웹 요청과 분리된다. Lambda는 처리 상태를 RDS 주 DB에 기록하기 위해 프라이빗 앱 서브넷 A/B에 VPC 연결한다. 외부 통신은 필요한 NAT/엔드포인트와 최소 권한 IAM으로 제한한다.
- 적어도 한 번 전달되는 메시지를 전제로 주문 ID+이벤트 ID 등 고유 키로 처리 기록을 관리한다. 외부 발송 등 부수 효과도 제공자의 멱등 키 또는 별도 발송 상태/재조정 절차를 활용한다. 순서 보장이 필요한 작업은 FIFO 큐 및 메시지 그룹 설계를 별도 검토한다.
- visibility timeout은 함수 timeout과 배치 대기 시간을 고려한다(최소 함수 timeout의 6배에 배치 대기 시간 추가 권고). 부분 배치 실패 응답을 사용하고, 재시도 한도를 초과하면 DLQ로 이동시켜 원인 수정 후 재처리한다. 큐 메시지 보존 기간과 DLQ 보존 기간을 설정한다.
- Lambda 이벤트 소스 최대 동시성, 함수 동시성 및 DB 연결 예산을 함께 제한한다. CloudWatch로 큐의 가장 오래된 메시지 나이, 가시 메시지 수, DLQ 메시지 수, Lambda Errors/Throttles 및 처리 시간을 관찰한다. 주문 확정 상태와 후속 처리 상태를 별도로 노출한다.

### 5.3 좋아지는 기둥과 비용·운영 부담

| AWS Well-Architected 기둥 | 개선 효과 | 추가 비용·운영 부담 |
| --- | --- | --- |
| 성능 효율성 | 핵심 주문 응답에서 후속 작업 제거, 소비 용량 독립 조절 | 배치·동시성·큐 지연 및 DB 연결 튜닝 |
| 안정성 | 큐가 일시적인 후속 작업 장애와 트래픽 급증을 흡수 | Outbox·멱등성·재시도·DLQ 복구·적체 대응 |
| 운영 우수성 | 후속 작업을 독립 배포·관측 | 분산 추적, 이벤트 스키마 호환, 재처리 절차 추가 |
| 보안 | 생산자와 소비자 최소 권한 분리 | SQS 암호화·큐 정책·Lambda 실행 역할·비밀정보 관리 |
| 비용 최적화 | 후속 작업에 요청 기반 실행 비용 적용 | SQS 요청, Lambda 호출·실행 시간, 로그, 네트워크 및 DB 비용 증가 |
| 지속 가능성 | 상시 실행 후속 작업 서버 의존 감소 | 중복 처리·과다 재시도·불필요한 로그 최소화 |

### 5.4 Mermaid 도식 — 주문 비동기 처리 상세

```mermaid
flowchart LR
    U["사용자"]
    subgraph REG["서울 리전 (ap-northeast-2)"]
        Q["SQS 주문 후속 작업"]
        DLQ["SQS DLQ"]
        L["Lambda · VPC 연결"]
        subgraph VPC["VPC"]
            subgraph A["가용영역 A"]
                subgraph PA["퍼블릭 서브넷 A"]
                    ALBA["ALB 노드 A"]
                end
                subgraph AA["프라이빗 앱 서브넷 A"]
                    WA["EC2 ASG 웹 그룹 A · Outbox 발행"]
                end
                subgraph DA["프라이빗 DB 서브넷 A"]
                    P["RDS 주 DB · 주문/Outbox/처리 기록"]
                end
            end
            subgraph B["가용영역 B"]
                subgraph PB["퍼블릭 서브넷 B"]
                    ALBB["ALB 노드 B"]
                end
                subgraph AB["프라이빗 앱 서브넷 B"]
                    WB["EC2 ASG 웹 그룹 B · Outbox 발행"]
                end
                subgraph DB["프라이빗 DB 서브넷 B"]
                    S["RDS 대기 DB"]
                    R["RDS 읽기 복제본"]
                end
            end
        end
    end
    U -->|"주문 HTTPS 요청 · CloudFront 경유"| ALBA
    U -->|"주문 HTTPS 요청 · CloudFront 경유"| ALBB
    ALBA -->|"HTTP 트래픽 분산"| WA
    ALBA -->|"HTTP 트래픽 분산"| WB
    ALBB -->|"HTTP 트래픽 분산"| WA
    ALBB -->|"HTTP 트래픽 분산"| WB
    WA -->|"주문·Outbox 동일 트랜잭션"| P
    WB -->|"주문·Outbox 동일 트랜잭션"| P
    WA -->|"커밋된 이벤트 발행"| Q
    WB -->|"커밋된 이벤트 발행"| Q
    Q -->|"이벤트 소스 매핑 · 배치 전달"| L
    Q -->|"재시도 한도 초과 메시지 이동"| DLQ
    L -->|"후속 처리 상태·멱등성 기록"| P
    P -.->|"동기 복제"| S
    P -.->|"비동기 복제"| R
```

이 도식은 주문 경로의 상세이며 정적 파일 및 캐시 조회 경로는 마지막 전체 구성에서 표시한다. Lambda 이벤트 소스 매핑은 SQS 메시지를 폴링한다. SQS/Lambda는 리전 관리형 서비스이며 Lambda의 VPC 연결을 통해 DB에 접근한다.

### 5.5 draw.io AWS 공식 아이콘 고도화 메모

AWS Cloud > 서울 리전 > VPC > AZ A/B > 퍼블릭 ALB·프라이빗 앱/캐시/DB 서브넷; 리전 밖 CloudFront, 리전 내 VPC 밖 S3·SQS·DLQ·Lambda·CloudWatch·ASG 관리 영역, IGW, ALB, EC2 그룹, ElastiCache 주/복제, RDS 주/대기/읽기 복제본, Lambda VPC 연결 및 Outbox 발행·이벤트 소비 경로.

## 6. 단계 전환 시 검증 항목

- 예상 동시 접속 수, 요청률(RPS), 주문 쓰기 비율, 응답 시간 목표(p95), 오류율 및 RTO/RPO를 정의한다.
- 정상 상태와 EC2 1대 중단 상태에서 목표 부하를 테스트하고, ALB 정상 대상 전환을 확인한다.
- RDS 장애 조치 및 백업 복원을 실습하고 연결 복구 시간, 주문 중복 여부, 데이터 정합성을 확인한다.
- 비용 예산과 알람을 설정한다. 실측 결과에 따라 인스턴스 크기, Auto Scaling 기준, DB 용량을 조정한다.

- CloudFront/ElastiCache 적중률, 캐시 만료 폭증, 읽기 복제 지연 및 복제본 장애 시 DB 부하를 검증한다.
- 피크 부하와 AZ 장애를 동시에 가정해 ASG 확장 시간, ALB 정상 대상 수, DB 연결 예산 및 정상 AZ의 여유 용량을 검증한다.
- Outbox 발행 실패·중복 이벤트·Lambda 부분 실패·DLQ 재처리·큐 적체 상황에서 주문 정합성과 후속 작업 지연을 검증한다.
- 1만~10만/50만/100만은 등록 또는 활성 사용자 수의 단계 예시이며 동시 접속/RPS/주문 쓰기 비율/트래픽 패턴 없이 용량이나 월 비용을 보장하지 않는다. 서울 리전 단가와 실측 사용량으로 비용을 산정한다.

## 참고 자료

- [AWS ALB — Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html)
- [AWS RDS — Multi-AZ DB instance deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [AWS RDS — Creating a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html)
- [AWS RDS — Multi-AZ failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)
- [RDS 읽기 복제본](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
- [CloudFront S3 원본](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorS3Origin.html)
- [EC2 Auto Scaling target tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- [Lambda와 SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [SQS 이벤트 소스 설정](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)

## 7. 사용자 100만 명 단계 전체 아키텍처 — 누적 구성

정적 파일은 CloudFront/S3, 동적 요청은 CloudFront/ALB/EC2 ASG, 반복 상품 조회는 ElastiCache와 읽기 복제본, 핵심 주문은 RDS 주 DB, 주문 후속 처리는 Outbox/SQS/Lambda를 사용한다. 두 AZ의 ALB 노드는 단일 ALB이고, EC2 그룹은 단일 ASG이다. CloudFront는 글로벌 서비스(리전 밖)에 있으며, S3·SQS·Lambda·CloudWatch·ASG 제어 기능은 리전 안 VPC 밖에 표시한다. Lambda는 VPC 연결을 통해 주 DB에 접근한다. RDS 주 DB에서 대기 DB로는 동기 복제, 읽기 복제본으로는 비동기 복제만 연결한다. 캐시 복제는 별도 점선으로 표시한다. 실제 NAT/엔드포인트, Lambda ENI 및 응답 경로는 가독성을 위해 생략한다. 대기 DB에 애플리케이션 읽기 요청은 없다.

```mermaid
flowchart LR
    U["사용자"]
    CF["CloudFront"]
    subgraph CLOUD["AWS Cloud"]
        subgraph REG["서울 리전 (ap-northeast-2)"]
            S3["S3 정적 파일 원본"]
            Q["SQS 주문 후속 작업 대기열"]
            DLQ["SQS DLQ"]
            L["Lambda 후속 작업 · VPC 연결"]
            ASG["EC2 Auto Scaling Group · AZ A/B"]
            CW["CloudWatch · 대상당 요청 수"]
            subgraph VPC["VPC"]
                IGW["Internet Gateway"]
                subgraph AZA["가용영역 A"]
                    subgraph PA["퍼블릭 서브넷 A"]
                        ALBA["ALB 노드 A"]
                    end
                    subgraph AA["프라이빗 앱 서브넷 A"]
                        WA["EC2 웹 서버 그룹 A"]
                    end
                    subgraph CA["프라이빗 캐시 서브넷 A"]
                        CP["ElastiCache 주 노드"]
                    end
                    subgraph DA["프라이빗 DB 서브넷 A"]
                        P["RDS 주 DB"]
                    end
                end
                subgraph AZB["가용영역 B"]
                    subgraph PB["퍼블릭 서브넷 B"]
                        ALBB["ALB 노드 B"]
                    end
                    subgraph AB["프라이빗 앱 서브넷 B"]
                        WB["EC2 웹 서버 그룹 B"]
                    end
                    subgraph CB["프라이빗 캐시 서브넷 B"]
                        CS["ElastiCache 복제 노드"]
                    end
                    subgraph DB["프라이빗 DB 서브넷 B"]
                        S["RDS 대기 DB"]
                        R["RDS 읽기 복제본"]
                    end
                end
            end
        end
    end
    U -->|"HTTPS 요청"| CF
    CF -->|"정적 파일 원본 요청 · 캐시 미스"| S3
    CF -->|"동적 HTTPS 원본 요청"| IGW
    IGW -->|"HTTPS 전달"| ALBA
    IGW -->|"HTTPS 전달"| ALBB
    ALBA -->|"HTTP 트래픽 분산"| WA
    ALBA -->|"HTTP 트래픽 분산"| WB
    ALBB -->|"HTTP 트래픽 분산"| WA
    ALBB -->|"HTTP 트래픽 분산"| WB
    WA -->|"캐시 조회·저장·무효화"| CP
    WB -->|"캐시 조회·저장·무효화"| CP
    CP -.->|"캐시 비동기 복제"| CS
    WA -->|"주문 쓰기·최신 읽기"| P
    WB -->|"주문 쓰기·최신 읽기"| P
    WA -->|"상품 읽기 · 캐시 미스"| R
    WB -->|"상품 읽기 · 캐시 미스"| R
    P -.->|"동기 복제"| S
    P -.->|"비동기 복제"| R
    ALBA -->|"요청 수 지표"| CW
    ALBB -->|"요청 수 지표"| CW
    CW -->|"스케일링 정책 지표"| ASG
    ASG -->|"인스턴스 증감·교체"| WA
    ASG -->|"인스턴스 증감·교체"| WB
    WA -->|"커밋된 Outbox 이벤트 발행"| Q
    WB -->|"커밋된 Outbox 이벤트 발행"| Q
    Q -->|"이벤트 소스 매핑 · 배치 전달"| L
    Q -->|"재시도 한도 초과 메시지 이동"| DLQ
    L -->|"처리 상태·멱등성 기록 · VPC 연결"| P
```
