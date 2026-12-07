# 쇼핑몰 주문 웹 서비스 — AWS 단계별 설계 초안

- 리전: 서울 (ap-northeast-2)
- 범위: 상품 조회·장바구니·주문 처리 웹 서비스의 웹/애플리케이션 및 관계형 DB 계층
- 전제: 사용자 수는 설계 단계의 구분이며 동시 접속자 수나 RPS를 확정하지 않는다. 실제 인스턴스 크기와 목표 용량은 부하 테스트로 결정한다.
- AZ A/B는 서로 다른 가용영역을 뜻하는 논리적 명칭이다. RDS는 MySQL 계열의 DB 인스턴스를 가정한다. 결제 외부 연동, CDN, DNS, 캐시, Kubernetes는 이번 초안 범위에서 제외한다.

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

## 3. 단계 전환 시 검증 항목

- 예상 동시 접속 수, 요청률(RPS), 주문 쓰기 비율, 응답 시간 목표(p95), 오류율 및 RTO/RPO를 정의한다.
- 정상 상태와 EC2 1대 중단 상태에서 목표 부하를 테스트하고, ALB 정상 대상 전환을 확인한다.
- RDS 장애 조치 및 백업 복원을 실습하고 연결 복구 시간, 주문 중복 여부, 데이터 정합성을 확인한다.
- 비용 예산과 알람을 설정한다. 실측 결과에 따라 인스턴스 크기, Auto Scaling 기준, DB 용량을 조정한다.

## 참고 자료

- [AWS ALB — Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html)
- [AWS RDS — Multi-AZ DB instance deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [AWS RDS — Creating a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html)
- [AWS RDS — Multi-AZ failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)
