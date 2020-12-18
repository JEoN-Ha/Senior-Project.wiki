# AWS: Amazon Web Service
AWS는 아마존에서 제공하는 클라우드 컴퓨팅 서비스를 말한다.
## AWS의 특징
AWS는 가상 컴퓨터를 제공하는 것을 넘어서 컨테이너 기반의 아마존 ECS, 아마존 EKS, 서버리스 컴퓨팅 AWS Lambda등 다양한 컴퓨팅 서비스를 제공하며 분석, 데이터베이스, 기계 학습, 스토리지, 네트워킹부터 블록체인, 인공위성, 양자 컴퓨팅까지 다양한 분야의 서비스들을 제공한다.
# AWS 시작하기
일단 공식 사이트에서 계정을 만든다. 이때 학교 계정(.ac.kr 등)으로 만들면 1년마다 AWS를 사용할 수 있는 무료 금액을 준다고 하니 웬만하면 학교용 계정으로 만들자
## [AWS 프리 티어](https://aws.amazon.com/ko/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc)
간단히 말해 평가판 같은 것이다. 프리 티어를 통해 AWS의 다양한 서비스를 무료로 사용할 수 있다.
- 12개월 무료가 주된 특징
- 계정 생성 후 1년간 아마존 EC2 t2.micro 750시간/월 무료
- 계정 생성 후 1년간 아마존 S3 5GB 무료
- 계정 생성 후 1년간 아마존 RDS db.t2.micro 750시간/월 무료
- 아마존 다이나모DB 25GB 무료
- AWS 람다 1백만 건/월, 최대 320만 초의 컴퓨팅 시간/월 무료
# AWS의 다양한 서비스
## 아마존 EC2
> 아마존 EC2Amazon EC2는 AWS를 대표하는 컴퓨팅 서비스입니다. 리눅스나 윈도우 환경의 컴퓨팅 자원을 가상 서버로 제공합니다. 리눅스 서버의 경우 SSH로 직접 접속해서 관리하는 것이 가능하기 때문에 기존의 서버 운영 환경과 가장 닮아있는 서비스라고 할 수 있습니다.
## **아마존 RDS: Relational Database Services**
> Amazon Relational Database Service(RDS)를 사용하면 클라우드에서 관계형 데이터베이스를 간편하게 설정, 운영 및 확장할 수 있습니다.

> Amazon RDS는 여러 데이터베이스 인스턴스 유형(메모리, 성능 또는 I/O 최적화)으로 제공되며 Amazon Aurora, PostgreSQL, MySQL, MariaDB, Oracle Database 및 SQL Server를 비롯한 6개의 익숙한 데이터베이스 엔진 중에서 선택할 수 있습니다. AWS Database Migration Service를 사용하여 기존 데이터베이스를 Amazon RDS로 손쉽게 마이그레이션 또는 복제할 수 있습니다.

**우리가 필요한 서비스가 아마존 RDS로 보인다.**

# Azure
Azure는 Microsoft에서 제공하는 클라우드 컴퓨팅 서비스를 말한다.
- Azure 또한 교육융 계정에 대해 여러가지 혜택을 준다.
# Reference

[아마존 웹 서비스(AWS, Amazon Web Serivces)란?](https://www.44bits.io/ko/keyword/amazon-web-service)
[AWS RDS 사용하기](https://velog.io/@noyo0123/AWS-RDS-%ED%94%84%EB%A6%AC%ED%8B%B0%EC%96%B4%EB%A1%9C-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0-gek2el89jw)
[Azure 웹앱에서 SQL DB사용하기](http://blog.weirdx.io/post/33551)