# 과제: 오늘 배운 내용 .md 만들기

---

# Docker 기반 AI 추론 서비스 구성
- 학습일: 2026.12.14
- 학습 주제: Docker, Redis, Queue, Pub/Sub, Worker

## 1. 학습 목적
<!-- 
- 기존 FastAPI + LLM 구조에는 어떤 문제가 있었는가?
- 웹 서버의 동시성과 AI 모델의 동시성은 어떻게 다른가?
- 오늘 Docker를 활용하여 어떤 구조를 만들고자 했는가?
 -->

기존에는 FastAPI 서버 내부에 LLM 인스턴스를 생성하여 추론을 수행하였다. 그러나 웹 서버의 동시 요청 처리 과정에서 하나의 모델 인스턴스에 여러 요청이 동시에 접근하는 문제가 발생할 수 있다. 

이를 해결 하기 위해 Queue와 Worker를 도입하고, Redis를 통해 작업과 결과를 전달하는 구조를 설계하였다. Docker를 활용하여 각 서비스를 독립적인 컨테이너로 구성하고자 한다.


## 2. Redis 도입

### 2.1. Redis란

<!-- Redis의 특징과 도입 목적을 이해한다 -->
Redis는 Remote (원격) dictionary (key:value 형태의 자료구조) server (프로그램)의 약자로, 메모리 기반의 Key:Value 데이터 저장소이다. 
데이터를 빠르게 읽고 쓸 수 있으며, 네트워크를 통해 여러 프로그램에서 접근 할 수 있다. 이번 실습에서는 영구적인 데이터 저장보다는 작업 대기열 관리와 서비스 간 메시지 전달을 목적으로 사용한다.

### 2.2. Redis 컨테이너 생성

<!-- docker-compose.yml에 추가한 redis 설정 작성 및 이해하기 -->
기존 `docker-compose.yml`dml `services` 하위에 다음 내용을 추가했었다.

```yaml 
redis:
    image: redis:8
```

이후 터미널에서 다음 명령어를 실행했었다.
```bash
docker compose up -d
```

핵심은 Redis는 직접 Dockerfile을 작성하지 않고, 이미 만들어진 공식 이미지를 가져와 컨테이너를 생성했다는 점이다.


### 2.3. Redis 접속 및 기본 명령어

<!-- 컨테이너 접속부터 Redis CLI 실행 및 종료까지 작성 -->

Step 1. Redis 컨테이너 내부 접속
```bash
docker exec -it docker-redis-1 bash
```

Step 2. Redis CLI 실행
```bash
redis-cli
```

Step 3. Redis 명령어 실습

| 명령어 | 기능 | 실습 예시 |
| --- | --- | --- |
| SET | Key: Value 저장 | `SET name alex` |
| GET | 값 조회 | `GET name` |
| DEl | 데이터 삭제 | `DEL name` |
| INCR | 정수 값 1 증가 | `INCR age` |
| PING | 연결상태 확인 | `PING` |

존재하지 않는 Key를 조회하면 `nil` 이 반환되고, `PING`명령에 정상적으로 응답하면 `PONG` 이 반환된다.

Step 4. 종료
```bash
exit
```

Redis CLI에서 나온 후 컨테이너의 bash에서도 종료하면 로컬 터미널로 돌아오기 된다. 일반 프롬프트에서는 `ctrl + D`를 두 번 사용해도 된다.

### 2.4. Queue 와 Pub/Sub

<!-- 두 개념의 차이와 오늘 실습에서의 역살 설명 -->

| 구분 | Queue | Pub/Sub |
|---|---|---|
| 목적 | 작업 전달 및 관리 | 메시지 전달 |
| 데이터 전달 방식 | 작업을 꺼내서 처리 | 구독자에게 메시지 전달 |
| 데이터 보관 여부 | 꺼내기 전까지 대기열에 존재 | 기본적으로 메시지를 보관하지 않음 |
| 관련 Redis 명령어 | LPUSH, RPOP | PUBLISH, SUBSCRIBE |
| 현재 프로젝트에서의 역할 | 추론 요청 전달 | 추론 결과 전달 |


## 3. API와 Worker의 분리

## 3.1. 폴더 구조 변경

<!-- 변경된 프로젝트 폴더 구조 작성 -->

```일반 텍스트
docker/
├── api/
│   ├── main.py
│   ├── connection.py
│   └── Dockerfile
├── worker/
│   ├── models/
│   │   └── Llama-3.2-1B-Instruct-Q4_K_M.gguf
│   ├── .dockerignore
│   ├── main.py
│   └── Dockerfile
└── docker-compose.yml
```


### 3.2. 각 서비스의 역할

| 서비스 | 역할 | 이미지 생성 방식 |
|---|---|---|
| API | 클라이언트 요청 및 응답 처리 | 직접 빌드 |
| DB | 데이터 저장 및 조회 | 공식 이미지 |
| Redis | 작업 대기열 및 메시지 전달 | 공식 이미지 |
| Worker | LLM모델 추론 수행 | 직접 빌드 | 

<!-- API와 Worker를 별도의 컨테이너로 분리한 이유는? -->

API와 worker는 수행하는 역할과 필요한 실행 환경이 다르므로 각각의 폴더와 Dockerfile을 구성해야한다. API는 웹 요청 처리를 담당하고, worker는 모델 추론을 전담하도록 분리한 것이다.


### 3.3. Dockerfile 작성

#### API Dockerfile
<!-- 실제 Dockerfile 코드 추가 -->
```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY main.py main.py
COPY connection.py connection.py
RUN pip install "fastapi[standard]" sqlalchemy pymysql cryptography
CMD ["fastapi", "run", "--reload"]
```


#### Worker Dockerfile
<!-- 실제 Dockerfile 코드 추가 -->
```dockerfile
FROM python:3.14
WORKDIR /app
COPY . .
RUN pip install llama-cpp-python redis
CMD ["python", "-u", "main.py"]     
```

각 명령어의 역할 정리
|명령어|역할|API|Worker|
|---|---|---|---|
|FROM| 베이스 이미지 지정|python:3.14-slim|python:3.14
|WORKDIR| 컨테이너 내부 작업 경로 설정|/app|/app|
|COPY| 파일을 이미지 내부로 복사 | 필요한 파일을 개별 복사 | 빌드 대상 파일 전체 복사 |
|RUN| 이미지 빌드 과정에서 명령 실행 | 웹 서버 및 DB 관련 라이브러리 설치 | LLM 추론 및 Redis 관련 라이브러리 설치 |
|CMD| 컨테이너 실행 시 기본 명령 지정 | FastAPI 서버 실행 | Python 프로그램 실행 |

<!-- 
- Dockerfile을 각각 작성한 이유는?
- 두 Dockerfile의 차이는?
- python -u 옵션의 역할은?
 -->


- `python -u`는 출력 버퍼링을 비활성화하여 worker의 로그를 즉시 확인 할 수 있도록 하는 옵션이다.
- 중요 포인트: RUN은 빌드 시점 vs. CMD는 실행 시점
- Dockerfile을 각각 작성한 이유: API와 Worker는 수행하는 역할, 필요한 라이브러리 및 프로그램 실행 방식이 서로 다르기 때문에 각각의 Dockerfile 작성이 필요함. 이를 통해 각 서비스의 실행 환경을 독립적으로 구성하고, 개별적인 관리 및 확장이 가능하도록 설계한 것이다.
- 두 Dockerfile의 차이:
    - FROM: 서로 다른 Python 베이스 이미지 사용
    - COPY: 소스코드를 이미지에 복사하는 범위의 차이
    - RUN: 각 서비스의 역할에 필요한 라이브러리 설치
    - CMD: FastAPI 웹 서버 실행과 Python 프로그램 실행의 차이
- 핵심: 서비스의 역할 분리 -> 실행 환경의 분리 -> Dockefile의 분리



## 4. Docker Compose를 활용한 서비스 구성

### 4.1. docker-compose.yml
<!-- 오늘 최종 수정한 yml 코드 추가 -->
```yaml
services:
  api:
    build: ./api
    ports:
      - "9000:8000"
    volumes:
      - ./api:/app

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: fastapi
    volumes:
      - local_db:/var/lib/mysql

  redis:
    image: redis:8

  worker:
    build: ./worker
    volumes:
      - ./worker:/app

volumes:
  local_db:
```
- 실습용 설정이므로 비밀번호가 직접 작성되어있지만, 실제 배포에서는 환경변수나 Secret 등을 이용하여 별도로 관리 해야함

### 4.2. 주요 설정의 의미

| 설정 | 의미 | 실습 예시 |
|---|---|---|
| build | Dockefile을 이용한 이미지 빌드 | `/api` |
| image | 사용할 이미지 지정 | `redis:8`|
| ports | 호스트와 컨테이너의 포트 연결 | `9000:8000` |
| volumes | 파일 및 데이터 연결 | `./worker:/app` |
| environment | 환경변수 설정 | `MYSQL_DATABASE` |

- 중요 포인트: 왜 API와 worker에는 각각 Dockerfile이 있지만, Docker compose 파일은 하나만 존재할까?
    - Dockerfile: 개별 서비스의 이미지 제작 방법을 정의하고
    - Docker Compose: 여러 서비스를 하나의 시스템으로 실행하고 관리

### 4.3. 컨테이너 실행 및 확인

<!-- 실행한 터미널 명령어 작성 -->

```bash
docker compose up -d
```
이미지가 존재 하지 않으면 빌드하거나 다운로드 하고, 필요한 컨테이너를 생성하여 실행한다.
Dockerfile을 수정한 이후 기존 이미지까지 다시 빌드하려면 다음 명령어를 사용 할 수 있다.
```bash
docker compose up -d --build
```

컨테이너 상태와 로그 확인:
```bash
docker compose ps -a
docker compose logs worker
```


<!-- Docker Desktop 실행 결과 스크린샷 추가 -->


### 4.4. Worker 컨테이너가 종료된 이유

<!-- 
- Worker는 왜 실행 직후 종료되었는가?
- Exited (0)은 무엇을 의미하는가?
- FastAPI 컨테이너는 왜 종료되지 않는가?
- 컨테이너와 메인 프로세스의 관계는?
-->

Docker 컨테이너는 메인 프로세스가 실행되는 동안 유지된다. Worker는 단순 출력 프로그램이므로 실행 완료 후 정상적으로 종료되었다. 반면 FastAPI 서버는 지속적으로 클라이언트 요청을 기다리고 처리하므로 실행 상태를 유지한다. 따라서 Worker도 지속적으로 작업을 처리하려면 반복 실행 구조가 필요하다.

`Exited(0)` 은 오류가 아니라 정상 종료를 의미한다.


## 5. 대용량 모델 파일 관리

### 5.1. .dockerignore

<!-- 
- .dockerignore 파일의 역할은?
- models/를 제외한 이유는?
-->

`worker/.dockerignore` 파일을 생성하고 안에 
```일반 텍스트 
models/
``` 
라고 작성함 : Dockerfile에서 `COPY . .` 을 사용하더라도 `models/` 폴더가 빌드 대상에서 제외되도록 한 설정이다.

- 모델 파일은 용량이 크다
- 이미지에 포함하면 이미지 용량과 빌드 시간이 증가할 수 있다.
- `.dockerignore` 를 사용하여 빌드 대상에서 제외한다.

### 5.2. Volume을 활용한 모델 연결
<!-- Worker의 volume 설정 코드 작성 -->

```yaml
worker:
  build: ./worker
  volumes:
    - ./worker:/app
```

<!-- 
- 이미지에 모델이 없어도 컨테이너에서 읽을 수 있는 이유는?
- Build time 과 Runtime의 차이는?
-->

|구분|Build Time | Runtime |
|---|---|---|
|시점|이미지 생성|컨테이너 실행|
|모델 파일 | 이미지에 포함하지 않음 | Volume을 통해 접근 |
|관련 설정| `.dockerignore`|`volumes`|

용량이 큰 모델 파일을 이미지에 포함하지 않고, volume을 통해 컨테이너에서 읽을 수 있도록 구성하였다. 이를 통해 이미지의 용량과 빌드 시간을 줄일 수 있다.


## 6. 전체 시스템 아키텍쳐

### 6.1. 서비스 간 통신

```python
import redis

redis_client = redis.from_url(
    "redis://redis:6379",
    decode_responses=True
)
```

| 구성 요소 | 의미 |
| --- | --- |
| `redis://` | Redis 연결 프로토콜 |
| `redis` | Docker compose 서비스 이름|
| `6379` | Redis 기본 포트 |
| `decode_responses=True` | 문자열 응답을 Python 문자열로 디코딩 |

<!-- 
- API는 어떻게 Redis에 접근하는가?
- redis://redis:6379의 각 부분은 무엇을 의미하는가?
- localhost를 사용하지 않는 이유는?
-->

Docker compose로 실행된 서비스들은 기본적으로 동일한 compose 네트워크에 연결된다. 따라서 다른 컨테이너에 접근할 때 서비스 이름을 호스트 주소로 사용할 수 있다. API컨테이너에서 Redis에 접근하기 위해 `localhost` 대신 `redis` 라는 서비스 이름을 사용하였다. 

### 6.2. 추론 서비스 실행 흐름

<!-- 
아래 흐름을 완성하거나 Mermaid로 직접 작성

Client
  → FastAPI
  → Redis Queue
  → Worker
  → Llama
  → Redis Pub/Sub
  → FastAPI
  → Client
 --> 

### 추론 서비스 목표 아키텍처

```mermaid
flowchart TD
    C["Client"]
    A["FastAPI"]
    Q["Redis Queue<br/>task_queue"]
    P["Redis Pub/Sub<br/>작업별 Channel"]
    W["Worker"]
    L["Llama 모델"]

    C -->|1. HTTP Request| A
    A -.->|2. Subscribe| P
    A -->|3. Enqueue| Q
    Q -->|4. Dequeue| W
    W -->|5. Inference| L
    L -->|추론 결과| W
    W -->|6. Publish| P
    P -->|7. 결과 수신| A
    A -->|8. HTTP Response| C

    style Q fill:#fff3cd,stroke:#d97706,color:#333
    style P fill:#dbeafe,stroke:#3b82f6,color:#333
    style A fill:#dcfce7,stroke:#16a34a,color:#333
    style W fill:#dcfce7,stroke:#16a34a,color:#333
```

- Queue: 추론 작업 전달 및 처리 순서 관리
- Pub/Sub: 작업별 추론 결과 전달
- FastAPI: 클라이언트 요청 및 응답 처리
- Worker: LLM 모델 추론 전담

※ 오늘 설계한 목표 아키텍처이며, 전체 기능 구현은 아직 진행 중이다.


### 6.3. Worker 확장

<!-- 
- Worker가 하나일 때와 여러 개일 때의 차이는?
- Queue와 다중 모델 인스턴스는 어떻게 연결되는가?
-->

하나의 worker는 하나의 모델 인스턴스를 독립적으로 사용하며 작업을 순차적으로 처리한다. 여러 worker를 구성하면 동일한 queue에서 각각 작업을 가져와 독립적인 모델 인스턴스로 추론할 수 있다. 이를 통해 개별 모델의 동시 접근 문제를 방지하면서 시스템 전체의 처리량을 높일 수 있다.

## 7. 오늘의 학습 결과
### 핵심 학습 내용

<!-- 오늘 배운 가장 중요한 개념 3가지 -->

1. Dockerfile과 Docker compose의 역할 및 차이를 이해한다
2. 컨테이너의 실행 상태는 내부 메인 프로세스의 실행 여부와 관련되어 있음을 이해한다
3. Docker와 Redis를 활용하여 웹 서버와 AI 추론 환경을 분리하고 확장 가능한 시스템을 구성하는 방법을 학습 한다

---

## 오늘의 개념 정리
| 기술 | 해결하고자 하는 문제 |
| --- | --- |
| Docker | 독립적인 서비스 실행 환경 구성 |
| Dockerfile | 개별 서비스 이미지 제작 |
| Docker compose | 여러 서비스의 통합 실행 및 관리 |
| Redis | 서비스 간 데이터 및 메시지 전달 |
| Queue | 모델에 대한 작업 접근 순서 관리 |
| Pub/Sub | 추론 결과 전달 |
| Worker | 모델 추론 전담 |
| volume | 이미지와 분리된 파일 및 데이터 접근 |
| .dockerignore | 불필요한 빌드 대상 제외 |

- 핵슴: 하나의 프로그램으로 구현했던 AI 서비스를 여러 독립적인 서비스로 분리하고, 이들이 서로 통신하면서 하나의 시스템으로 작동하도록 구성하는 방법을 이해해야한다!