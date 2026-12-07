# 참조 아키텍처 도식

## Amazon EKS 기반 Kubernetes 아키텍처

```mermaid
flowchart LR
    User["사용자"]
    Route53["Amazon Route 53"]
    CloudFront["Amazon CloudFront"]
    S3["Amazon S3 버킷"]

    subgraph Control["AWS 관리형 VPC - EKS Control Plane"]
        API["Kubernetes API Server"]
        Ingress["Ingress - ALB / IP Target"]
        Service["Service - ClusterIP"]
        Deployment["Deployment - replicas: 2"]
    end

    subgraph VPC["사용자 VPC"]
        subgraph Public["퍼블릭 서브넷 A · B"]
            ALB["Application Load Balancer"]
        end

        subgraph EKS["Amazon EKS - 데이터 플레인"]
            subgraph PrivateA["프라이빗 앱 서브넷 A"]
                subgraph NodeA["EC2 워커 노드 A"]
                    PodA["웹 애플리케이션 Pod A"]
                    LBC["AWS Load Balancer Controller"]
                end
            end
            subgraph PrivateB["프라이빗 앱 서브넷 B"]
                subgraph NodeB["EC2 워커 노드 B"]
                    PodB["웹 애플리케이션 Pod B"]
                end
            end
        end

        subgraph DBA["프라이빗 DB 서브넷 A"]
            Primary[("RDS 주 DB")]
        end
        subgraph DBB["프라이빗 DB 서브넷 B"]
            Standby[("RDS 대기 DB")]
        end
    end

    User -->|DNS 조회| Route53
    User -->|HTTPS 정적 파일 요청| CloudFront
    CloudFront -->|HTTPS 정적 파일 조회| S3
    User -->|HTTPS API 요청| ALB
    ALB -->|HTTP 요청 전달 - Pod IP| PodA
    ALB -->|HTTP 요청 전달 - Pod IP| PodB
    PodA -->|읽기·쓰기| Primary
    PodB -->|읽기·쓰기| Primary
    Primary -. 동기 복제 .-> Standby

    Ingress -. 백엔드 Service 지정 .-> Service
    Service -. Pod 라벨 선택 .-> PodA
    Service -. Pod 라벨 선택 .-> PodB
    Deployment -. ReplicaSet을 통한 복제본 관리 .-> PodA
    Deployment -. ReplicaSet을 통한 복제본 관리 .-> PodB
    NodeA -. Kubernetes API 통신 .-> API
    NodeB -. Kubernetes API 통신 .-> API
    LBC -. Kubernetes API 리소스 감시 .-> API
    LBC -. ALB 및 대상 그룹 구성 .-> ALB
```

## 설계 설명

- Route 53, CloudFront, S3 및 RDS Multi-AZ DB 인스턴스 구성은 유지한다.
- 기존 독립 EC2 웹 서버를 프라이빗 서브넷의 EKS 관리형 EC2 노드 그룹과 웹 애플리케이션 Pod로 전환한다. Deployment는 복제본 2개를 관리하며, topology spread constraints 등으로 AZ 분산을 구성한다. 도식은 정상 배치 예시이다.
- EKS Control Plane은 AWS 관리형 VPC에 위치한다. Ingress, Service, Deployment는 Kubernetes API의 논리적 리소스이며 물리 서버나 요청 경유지가 아니다.
- AWS Load Balancer Controller는 Ingress를 감시하고 ALB와 대상 그룹을 구성한다. IP 대상 모드(`alb.ingress.kubernetes.io/target-type: ip`)에서 ALB는 ClusterIP Service를 실제 경유하지 않고 Pod IP로 직접 전달한다. Controller 위치는 예시이며 실제 배치는 스케줄링에 따른다.
- 외부 HTTPS는 ALB에서 TLS 종료하며 내부 앱 트래픽은 HTTP로 가정한다. 내부 구간 암호화가 필요하면 HTTPS 백엔드로 별도 설정한다.
- Pod는 RDS 주 DB의 엔드포인트로 읽기·쓰기를 수행한다. RDS 대기 DB는 동기 복제 및 장애 조치용이다.
- 실선은 DNS 및 서비스 트래픽, 점선은 제어·논리적 관계 또는 DB 복제를 의미한다. NAT/ VPC 엔드포인트, IAM, 보안 그룹, 인증서 등의 세부 설정은 도식 범위에서 생략했다.

참고: [Amazon EKS ALB Ingress](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html), [EKS Control Plane](https://docs.aws.amazon.com/eks/latest/best-practices/control-plane.html)
