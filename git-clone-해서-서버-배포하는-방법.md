# Spring Boot 프로젝트 AWS 배포 가이드 (EC2 + RDS)

이 문서는 Spring Boot 애플리케이션을 AWS EC2와 RDS를 사용하여 배포하는 전체 과정을 정리한 가이드입니다.

---

## 1. AWS 리소스 생성

### EC2 인스턴스 생성

* Amazon Linux 2 (또는 Ubuntu) 선택
* 키 페어 생성 및 다운로드 (`.pem`)
* 퍼블릭 IP 할당
* 인스턴스 유형: `t2.micro` (프리 티어)
* 스토리지: 8GB 이상 권장

### EC2 보안 그룹 설정

* 인바운드 규칙 추가:

  * SSH (22): **내 IP**만 허용 (`xxx.xxx.xxx.xxx/32`)
  * HTTP (80): `0.0.0.0/0`
  * Custom TCP (8080): `0.0.0.0/0` → Spring Boot 서버 접속용

### RDS 인스턴스 생성

* 엔진: MySQL (프리 티어)
* 마스터 사용자 이름 / 비밀번호 설정
* DB 이름: `BTC_TradingDB` 등으로 생성 가능
* 퍼블릭 액세스 허용: **예**

### RDS 보안 그룹 설정

* 인바운드 규칙 추가:

  * 유형: MySQL/Aurora
  * 포트: 3306
  * 소스:

    * 방법 1: EC2 퍼블릭 IP (`xxx.xxx.xxx.xxx/32`)
    * 방법 2 (**추천**): EC2 인스턴스의 보안 그룹 ID

---

## 2. EC2 환경 구성

### 필수 패키지 설치 (Amazon Linux 2 기준)

```bash
sudo yum update -y
sudo yum install -y git java-21-openjdk mariadb105
```

### Gradle 설치

#### 방법 1: 수동 설치

```bash
wget https://services.gradle.org/distributions/gradle-8.6-bin.zip
unzip gradle-8.6-bin.zip -d /opt/gradle
export PATH=$PATH:/opt/gradle/gradle-8.6/bin
```

#### 방법 2: 프로젝트에 Gradle Wrapper 포함된 경우

* `./gradlew` 명령어 사용 가능

---

## 3. 프로젝트 배포 준비

### Git 프로젝트 클론

```bash
git clone <your-repo-url>
cd <your-project>
```

### application.yml 작성 예시

```yaml
spring:
  datasource:
    url: jdbc:mysql://<RDS-ENDPOINT>:3306/<DB-NAME>?serverTimezone=Asia/Seoul
    username: <DB-USERNAME>
    password: <DB-PASSWORD>
    driver-class-name: com.mysql.cj.jdbc.Driver

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format_sql: true

server:
  port: 8080
  address: 0.0.0.0
```

> ⚠️ 비밀번호, JWT 키 등 민감 정보는 환경변수 또는 외부 설정으로 관리하는 것을 권장합니다.

---

## 4. 빌드 및 실행

### Gradle로 .jar 파일 생성

```bash
./gradlew bootJar -x test
```

→ `build/libs` 디렉토리에 `.jar` 파일 생성됨

### `nohup`을 사용한 백그라운드 실행

```bash
cd build/libs
nohup java -jar backend-0.0.1-SNAPSHOT.jar > app.log 2>&1 &
```

### 실행 확인

```bash
ps aux | grep java
tail -f app.log
```

---

## 5. 외부 접속 확인

### 기본 접속 URL

```text
http://<EC2-PUBLIC-IP>:8080/
```

예: `http://13.125.210.125:8080/`

### Swagger UI (설정되어 있는 경우)

```text
http://<EC2-PUBLIC-IP>:8080/swagger-ui/index.html
```

---

## 6. RDS 확인 및 데이터베이스 생성

### EC2에서 RDS 접속

```bash
mysql -h <RDS-ENDPOINT> -u <USERNAME> -p
```

### 데이터베이스 존재 여부 확인 및 생성

```sql
SHOW DATABASES;
CREATE DATABASE BTC_TradingDB CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

---

## 7. 추천 후속 작업

* `systemd`로 서비스 등록 → EC2 재시작 시 자동 실행
* `application-prod.yml` 등 프로파일 분리
* HTTPS 설정 (Let's Encrypt 등)
* 로그 시스템 연동 (CloudWatch, ELK 등)
* 비밀 설정은 환경 변수 또는 AWS Parameter Store로 분리 관리

---

이 가이드는 Spring Boot 프로젝트의 EC2 + RDS 배포 과정을 완전하게 구성하고 있으며, 보안과 확장성을 고려한 실전 운영에도 도움이 됩니다.
