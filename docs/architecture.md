# 참조 아키텍처 도식

```mermaid
flowchart LR
    User["사용자"]
    Route53["Amazon Route 53"]
    CloudFront["Amazon CloudFront"]
    S3["Amazon S3 버킷"]

    subgraph VPC["VPC"]
        subgraph Public["퍼블릭 서브넷 (AZ A · B)"]
            ALB["Application Load Balancer"]
        end

        subgraph PrivateWebA["프라이빗 웹 서브넷 A"]
            EC2A["EC2 웹 서버 A"]
        end

        subgraph PrivateWebB["프라이빗 웹 서브넷 B"]
            EC2B["EC2 웹 서버 B"]
        end

        subgraph PrivateDBA["프라이빗 DB 서브넷 A"]
            Primary[("RDS 주 DB")]
        end

        subgraph PrivateDBB["프라이빗 DB 서브넷 B"]
            Standby[("RDS 대기 DB")]
        end
    end

    User -->|DNS 조회| Route53
    User -->|정적 파일 요청| CloudFront
    CloudFront -->|정적 파일 조회| S3
    User -->|HTTPS 요청| ALB
    ALB -->|HTTPS 요청 전달| EC2A
    ALB -->|HTTPS 요청 전달| EC2B
    EC2A -->|읽기·쓰기| Primary
    EC2B -->|읽기·쓰기| Primary
    Primary -. 동기 복제 .-> Standby
```
