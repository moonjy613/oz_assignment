# FastAPI 학습 노트

- 학습 기간: 2026.12.01 ~ 2026.12.10
- 학습 주제: FastAPI 기반 백엔드 개발 및 LLM Serving
- 학습 목적:

---

## 1. FastAPI 기초

### 1.1. API와 REST API
핵심 개념
- API (Application Programming Interface): 서로 다른 소프트웨어가 정해진 규칙에 따라 기능이나 데이터를 주고 받을 수 있도록 하는 인터페이스
- REST API: HTTP를 활용하여 자원 (resource)를 중심으로 요청과 응답을 설계하는 API 방식
- Client와 Server가 API를 통해 소통하는 원리는 마치 음식점에서 손님(client)과 주방장(server)이 알바생(API)를 통해 소통하는 방식과 비슷하다고 생각했다. 

### 1.2. FastAPI란?
FastAPI를 정의한다면, Python 기반의 웹 API 개발 프레임워크 라고 한다. FastAPI를 사용하여 다음과 같은 기능들을 비교적 쉽게 구현할 수 있다:
- HTTP 요청 및 응답 처리
- URL에 따른 함수 연결 (Routing)
- Pydantic을 활용한 데이터 검증
- Swagger API 문서 자동 생성
- 비동기 프로그래밍 지원

가장 기본적인 FastAPI 코드를 예시로 들어보겠다

```python
from fastapi import FastAPI  # fastapi 라이브러리에서 FastAPI 클래스 가져오기

app = FastAPI()  # FastAPI 애플리케이션 객체 생성

@app.get("/")  # 루트 경로("/")에 대한 GET 요청을 처리하도록 라우트 등록
def hello():  # 해당 요청을 처리할 Handler 함수 정의
    return {"message": "Hello World"}  # Dictionary를 JSON 응답으로 반환
```

실행 명령은 터미널에서 해준다
```bash
fastapi dev main.py
```
### 1.3. Endpoint와 Handler

```python
@app.get("/users")  # get: HTTP method; "/users": Path
def get_users():    # get_users(): Handler
    return {"users": []}
```

| 용어 | 의미 |
|---|---|
|HTTP Method|요청의 목적 및 유형|
|Path|요청을 보내는 경로|
|Endpoint|특정 HTTP method와 Path로 접근하려는 API 지점|
|Handler|해당 요청을 실제로 처리하는 함수|
|Decorator|FastAPI에 경로와 처리 함수를 연결하는 역할 |
* `GET /users`와 `POST /users`는 Path (/users)는 동일하지만, 서로 다른 API 동작을 수행한다.

### 1.4. HTTP Method와 CRUD

표로 정리하면 더 명확하다

|CRUD|HTTP Method|역할|예시|
|---|---|---|---|
|Create|POST|데이터 생성|POST /users|
|Read|GET|데이터 조회|GET /users/1|
|Update|PUT|데이터 전체 교체|PUT /users/1|
|Update|PATCH|데이터 일부 수정|PATCH /users/1|
|Delete|DELETE|데이터 삭제|DELETE /users/1|

### 1.5. Request와 Response
사용자가 서버에 데이터를 전달하는 대표적인 세 가지 방법
- **Path Parameter**: 특정 자원 식별
    - 예시: `/users/1`
```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

- **Query Parameter**: 검색, 필터링, 조회 조건
    - 예시: `/users?limit=10`
```python
@app.get("/users")
def get_users(limit: int = 10):
    return {"limit": limit}
```

- **Request Body**: 생성 및 수정할 데이터 전달
    - 예시: `{JSON 데이터}`
```python
from pydantic import BaseModel

class CreateUserRequest(BaseModel):
    name: str
    age: int

@app.post("/users")
def create_user(user: CreateUserRequest):
    return user
```


### 1.6. Pydantic과 데이터 검증

Pydantic이란? 
- 파이썬의 타입힌트를 기반으로 데이터 구조를 정의하고 검증 하는 라이브러리
- 클라이언트 요청을 받고 필수 필드, 데이터 타입, 유효성 검증 등 Pydantic validation을 거쳐 성공 혹은 실패 결과를 낸다


### 1.7. HTTP Status Code와 HTTPException

|Status Code|의미
|---|---|
|200| 요청 성공|
|201|자원 생성 성공|
|204|요청 성공, 응답 본문 없음 (삭제 성공할때 나옴)|
|400|잘못된 요청|
|404|자원을 찾을 수 없음|
|409|데이터 충돌|
|422|요청 데이터 검증 실패|
|500|서버 내부 오류|

HTTPException 사용 예시:
```python
from fastapi import HTTPException

if user is None:
    raise HTTPException(
        status_code=404,
        detail="User not found"
    )
```
`return`이 아니라 `raise` 를 사용하는 이유는?
- 예외를 발생시켜 현재 함수의 정상 실행을 중단하고 FastAPI가 오류 응답을 반환하도록 하기 위해서다


### 1.8. Swagger를 활용한 API 테스트

- **Swagger**란?
    - API의 구조와 사용 방법을 시각적으로 확인하고 테스트 할 수 있는 도구
    - FastAPI는 Swagger UI를 기본적으로 제공함
- **w접속 방법**
    - FastAPI 서버 실행 후 아래 주소로 접속한다
    - http://127.0.0.2:8000/docs
- **활용 목적**
    - 구현된 Endpoint 및 HTTP Method 확인
    - 요청에 필요한 Parameter 및 Request Body 확인
    - 별도의 프론트엔드 구현 없이 API 테스트
    - Response 및 HTTP Status code 확인

FastAPI는 OpenAPI 명세를 기반으로 API 문서를 자동 생성한다. API 문서를 생성한다는게 무슨 뜻이냐고?
- API 문서란, 해당 API를 어떻게 사용해야 하는지 설명하는 일종의 사용 설명서이다.
    - 어떤 Endpoint가 존재하는가?
    - 어떤 HTTP Method를 사용해야 하는가?
    - 어떤 데이터를 어떤 형식으로 전달해야 하는가?
    - 어떤 형태의 응답을 받을 수 있는가?
- FastAPI는 이러한 정보를 별도로 문서화하지 않아도 코드를 기반으로 자동 생성하며, Swagger UI를 통해 시각적으로 확인하고 테스트 할 수 있도록 제공한다
- 쉽게 말해, OpenAPI는 API 사용 설명서를 작성하기 위한 표준 규격이며, Swagger UI는 그 설명서를 사람이 사용할 수 있도록 시각화 하는 도구이다
- FastAPI 장점: 개발자가 코드를 작성하면 이러한 사용 설명서까지 자동으로 만들어줌!!

---

## 2. Database 및 SQLAlchemy

### 2.1. Database의 필요성
- Database란?
    - 데이터를 체계적으로 저장, 조회, 수정 및 관리할 수 있도록 구성된 데이터 저장소
- 메모리 기반 데이터 저장의 한계:  
    - 파이썬의 List나 Dictionary에 저장한 데이터는 서버 종료 또는 재시작 시 소실된다
    - 데이터 검색, 동시 접근 및 데이터 무결성 관리가 어렵다
- Data Persistence (데이터 영속성)란?
    - 프로그램이 종료되더라도 저장된 데이터가 유지되는 특성
    - 데이터베이스를 활용하여 데이터의 영속성을 확보할 수 있다.

### 2.2. SQLite와 MySQL

SQLite와 MySQL은 모두 관계형 데이터베이스 관리 시스템(RDBMS: relational database management system)이다.

<!-- 비교표 작성 -->
|구분|SQLite|MySQL|
|---|---|---|
|구조|파일 기반| Clinet-Server기반|
|별도 DB 서버|불필요|필요|
|초기 설정|간단함|상대적으로 복잡함|
|동시 쓰기 처리|제한적|상대적으로 유리|
|주요 활용|소규모 프로젝트, 테스트|웹 서비스, 다중 사용자 환경|


### 2.3. ORM이란?
- ORM (Object-Relational Mapping)의 정의: 
    - 객체 지향 프로그래밍의 객체와 관계형 데이터베이스의 데이터를 연결하는 기술
- ORM을 사용하는 이유:
    - SQL을 직접 작성하지 않고 python의 클래스, 객체 및 메서드를 활용하여 db를 다룰 수 있다.
    - 코드 가독성 + 유지보수 향상
- Python 객체와 Database의 매핑 관계:
    |Python|Database|
    |---|---|
    |Class|Table|
    |Attribute|Column|
    |Object (instance)|Row|
    |Attribute value|columne value|

- SQL과 ORM 코드 비교:

SQL을 직접 사용하는 경우:

```sql
SELECT * FROM users WHERE id = 1;
```

SQLAlchemy ORM을 사용하는 경우:

```python
stmt = select(User).where(User.id == 1)
user = session.execute(stmt).scalar_one_or_none()
```

ORM을 사용하더라도 내부적으로는 SQL이 생성되고 실행된다.

### 2.4. SQLAlchemy의 주요 구성 요소
SQLAlchemy는 Python에서 관계형 Database를 다루기 위한
라이브러리로, SQL Toolkit과 ORM 기능을 제공한다.

| 구성 요소 | 역할 |
|---|---|
| Engine | Database 연결 및 Connection Pool 관리 |
| Model | Python 객체와 Database Table의 매핑 정의 |
| Session | Database 작업 및 Transaction 관리 |

#### Database 연동 구조

```mermaid
flowchart TD
    A[FastAPI Handler] <--> B[Session]
    B -. 매핑 정보 활용 .-> C[Model]
    B <--> D[Engine]
    D <--> E[(Database)]
```


### 2.5. SQLAlchemy를 활용한 CRUD

#### Create — 데이터 생성

```python
user = User(name="John", age=30)

session.add(user)
session.commit()
session.refresh(user)
```

#### Read — 데이터 조회

```python
stmt = select(User).where(User.id == 1)
user = session.execute(stmt).scalar_one_or_none()
```

#### Update — 데이터 수정

```python
user.age = 31

session.commit()
session.refresh(user)
```

#### Delete — 데이터 삭제

```python
session.delete(user)
session.commit()
```

※ 위 Update 및 Delete 예시는 조회 대상 user가 존재한다는
전제하에 작성하였다.

#### 주요 메서드

| 메서드 | 역할 |
|---|---|
| select() | 조회 대상 정의 |
| where() | 조회 조건 설정 |
| execute() | SQL 구문 실행 |
| scalar() | 첫 번째 행의 첫 번째 값 반환 |
| scalars() | 각 행의 첫 번째 값을 가져오는 결과 객체 반환 |
| scalar_one_or_none() | 단일 결과 또는 None 반환 |
| add() | 객체를 Session에 등록 |
| flush() | 변경 사항을 SQL로 DB에 전달 |
| commit() | Transaction 변경 사항 확정 |
| refresh() | DB의 최신 데이터로 객체 갱신 |
| delete() | 객체 삭제 예약 |
| rollback() | 확정되지 않은 Transaction 취소 |
| close() | Session 자원 정리 |

#### Transaction이란?

Database에서 수행되는 하나의 논리적인 작업 단위이다.

- commit(): 작업 결과를 확정한다.
- rollback(): 확정되지 않은 작업을 취소한다.

### 2.6. Dependency Injection과 Depends()
- **Dependency Injection(의존성 주입):**
  - 함수가 필요한 객체나 기능을 직접 생성하지 않고
    외부에서 전달받는 설계 방식이다.

- **사용 목적:**
  - 코드 중복 감소
  - 재사용성 및 유지보수성 향상
  - Session과 같은 자원의 효율적인 관리

#### 구현 방법

```python
from fastapi import Depends
from sqlalchemy.orm import Session

def get_session():
    with Session(engine) as session:
        yield session
```

```python
@app.get("/users")
def get_users(session: Session = Depends(get_session)):
    users = session.scalars(select(User)).all()
    return users
```

- **get_session():** Session을 생성하고 전달하는 의존성 함수
- **Depends():** FastAPI가 의존성 함수를 실행하고 그 결과를
  Handler에 전달하도록 하는 기능
- **yield:** Session을 Handler에 전달하고, 이후 자원 정리
  과정이 실행될 수 있도록 한다.

#### 실행 흐름

```mermaid
flowchart TD
    A[Client Request] --> B[Depends]
    B --> C[get_session 실행]
    C --> D[Session 생성 및 yield]
    D --> E[Handler 실행]
    E --> F[Database 작업]
    F --> G[Response 처리]
    G --> H[Session 정리]
```
### 2.7. Alembic과 Database Migration
- Migration이란?
    - Database schema의 변경 사항을 기존 database에 반영하고 관리하는 과정
- Alembic이란?
    - SQLALchemy 기반 프로젝트의 database migration 도구
- 사용하는 이유:
    - database schema 변경 이력 관리
    - 개발 환경 간 database 구조 일관성 유지
    - migration 적용 및 이전 버전으로 복귀
Python의 모델을 수정하더라도 기존 db의 table 구조가 자동으로 변경되는 것은 아니므로 **migration**이 필요하다.

<!-- 주요 명령어 비교표 작성 -->

| 명령어 | 역할 |
|---|---|
| `alembic init alembic` | Alembic 초기 설정 |
| `alembic revision --autogenerate -m "message"` | Migration 파일 생성 |
| `alembic upgrade head` | 최신 Migration 적용 |
| `alembic downgrade -1` | 이전 Migration으로 복귀 |
| `alembic current` | 현재 적용된 Revision 확인 |
| `alembic history` | Migration 변경 이력 확인 |
| `alembic check` | 추가 Migration 필요 여부 점검 |

#### Migration 실행 흐름

```mermaid
flowchart TD
    A[SQLAlchemy Model 변경]
    A --> B[Migration 파일 생성]
    B --> C[Migration 파일 검토]
    C --> D[alembic upgrade head]
    D --> E[Database Schema 변경]
```

### Key Takeaways

- Database를 활용하면 데이터의 영속성을 확보할 수 있다.
- ORM은 Python 객체와 관계형 Database를 연결하는 기술이다.
- SQLAlchemy는 Engine, Model, Session을 활용하여 Database 작업을 관리한다.
- Dependency Injection을 통해 Session 관리 코드의 중복을 줄일 수 있다.
- Alembic을 활용하여 Database Schema의 변경 이력을 관리할 수 있다.

---

## 3. BackgroundTasks

### 3.1. BackgroundTasks란?

- FastAPI에서 사용자에게 응답을 반환한 후 백그라운드에서
  후속 작업을 실행할 수 있도록 제공하는 기능이다.
- 즉시 완료할 필요가 없는 작업을 API 응답과 분리할 수 있다.

### 3.2. BackgroundTasks의 필요성

일반적인 API에서는 Handler 내의 작업이 완료된 후 사용자에게
응답을 반환한다.

BackgroundTasks를 사용하면 주요 작업을 완료한 후 사용자에게
먼저 응답을 반환하고, 후속 작업은 백그라운드에서 실행할 수 있다.

이를 통해 사용자의 응답 대기 시간을 줄일 수 있다.

#### 실행 흐름 비교

```mermaid
flowchart TD
    subgraph A[BackgroundTasks 미사용]
        A1[Client Request] --> A2[주요 작업]
        A2 --> A3[후속 작업]
        A3 --> A4[Response]
    end

    subgraph B[BackgroundTasks 사용]
        B1[Client Request] --> B2[주요 작업]
        B2 --> B3[Background Task 등록]
        B3 --> B4[Response]
        B4 --> B5[Background Task 실행]
    end
```

### 3.3. 구현 방법 및 활용 사례

#### 주요 활용 사례

- 이메일 발송
- 알림 전송
- 로그 기록
- 가벼운 후속 데이터 처리

#### 구현 예시

```python
from fastapi import FastAPI, BackgroundTasks

app = FastAPI()

def send_email(email: str):
    print(f"Sending email to {email}")

@app.post("/register")
def register(email: str, background_tasks: BackgroundTasks):

    # 백그라운드에서 실행할 함수 및 인자 등록
    background_tasks.add_task(send_email, email)

    # 사용자에게 응답 반환
    return {"message": "Registration successful"}
```

| 구성 요소 | 역할 |
|---|---|
| BackgroundTasks | 백그라운드 작업 관리 객체 |
| add_task() | 실행할 함수 및 인자 등록 |
| send_email() | 백그라운드에서 실행할 함수 |

### 3.4. BackgroundTasks의 한계

#### 1. 무거운 연산 처리의 한계

- FastAPI 애플리케이션 프로세스 내에서 실행된다.
- 무거운 연산을 수행할 경우 서버 자원을 사용하여
  다른 API 요청 처리에 영향을 줄 수 있다.
- AI 모델 추론 등 무거운 작업에는 별도의 Worker를
  활용하는 구조가 더 적합할 수 있다.

#### 2. 작업 실패 관리의 한계

- 사용자에게 응답을 반환한 이후 작업이 실패할 수 있다.
- 작업 상태 추적 및 자동 재시도 기능을 기본적으로 제공하지 않는다.
- 서버 종료 시 완료되지 않은 작업이 유실될 수 있다.

### Key Takeaways

- BackgroundTasks는 API 응답과 후속 작업을 분리하는 기능이다.
- 전체 작업 시간을 줄이기보다는 사용자의 응답 대기 시간을 줄인다.
- 별도의 독립적인 Worker에서 실행되는 것은 아니다.
- 무거운 연산 및 안정적인 작업 관리에는 한계가 있다.
- 이러한 한계를 해결하기 위해 Task Queue와 독립적인 Worker를
  활용하는 아키텍처를 고려할 수 있다.

---

## 4. 동기 및 비동기 프로그래밍

### 4.1. 동기(Synchronous)와 비동기(Asynchronous)

- **동기(Synchronous):**
  - 호출한 작업이 완료될 때까지 기다린 후 다음 작업을 수행하는 방식이다.

- **비동기(Asynchronous):**
  - 작업의 완료를 기다리는 동안 다른 작업을 수행할 수 있는 방식이다.
  - 대기 시간을 활용하여 전체 작업의 처리 효율을 높일 수 있다.

비동기 프로그래밍의 목적은 개별 작업의 실행 속도를
높이는 것이 아니라, 대기 시간을 효율적으로 활용하는 것이다.

### 4.2. CPU-bound와 I/O-bound

| 구분 | CPU-bound | I/O-bound |
|---|---|---|
| 정의 | CPU 연산이 주요 병목인 작업 | 입출력 대기가 주요 병목인 작업 |
| 주요 소요 시간 | 연산 시간 | 대기 시간 |
| 예시 | 이미지 연산, CPU 기반 AI 추론 | DB 조회, 외부 API 호출 |
| 주요 해결 방향 | 병렬 처리, 연산 최적화 | 비동기 처리 |

- CPU-bound 작업은 async와 await만으로 연산 속도가 빨라지지 않는다.
- I/O-bound 작업은 대기 시간 동안 다른 작업을 수행할 수 있으므로
  비동기 프로그래밍에 적합하다.

### 4.3. 비동기 프로그래밍이 효과적인 조건

1. 작업 수행 과정에서 대기 시간이 존재해야 한다.
2. 대기 시간 동안 수행할 수 있는 다른 작업이 존재해야 한다.

예를 들어 Database에 데이터를 요청한 후 응답을 기다리는 동안
다른 사용자의 API 요청을 처리할 수 있다.

두 조건이 충족되지 않는다면 비동기 처리의 효과는 제한적이다.

### 4.4. Blocking과 Non-blocking

- **Blocking:**
  - 작업이 완료될 때까지 현재 실행 흐름이 차단되는 방식이다.

- **Non-blocking:**
  - 작업이 완료될 때까지 현재 실행 흐름을 차단하지 않는 방식이다.

#### 코드 비교

Blocking:

```python
import time

time.sleep(3)
```

비동기 대기:

```python
import asyncio

await asyncio.sleep(3)
```

time.sleep()은 현재 Thread를 차단하지만,
asyncio.sleep()은 대기하는 동안 Event Loop가
다른 Coroutine을 실행할 수 있도록 한다.

### 4.5. Event Loop와 Coroutine

#### Event Loop

- 비동기 작업의 실행 및 재개를 관리하는 실행 구조이다.
- 특정 Coroutine이 I/O 작업을 기다리는 동안
  실행 가능한 다른 Coroutine을 처리한다.

#### Coroutine

- 실행을 일시 중단하고 이후 다시 재개할 수 있는 작업이다.
- Python에서는 일반적으로 async def를 통해 Coroutine 함수를 정의한다.
- Coroutine 함수를 호출하면 Coroutine 객체가 생성된다.

```python
async def task():
    await asyncio.sleep(3)

coroutine = task()
```

Coroutine 객체를 생성하는 것만으로는 함수 내부의 코드가
실행되지 않는다. await 또는 asyncio.run() 등을 통해
실행할 수 있다.

#### 비동기 작업 실행 흐름

```mermaid
flowchart TD
    A[Coroutine A 실행]
    A --> B[await I/O 작업]
    B --> C[Coroutine A 일시 중단]
    C --> D[Event Loop가 다른 Coroutine 실행]
    D --> E{I/O 작업 완료?}
    E -->|No| D
    E -->|Yes| F[Coroutine A 실행 재개]
    F --> G[작업 완료]
```

### 4.6. async와 await

| 키워드 | 역할 |
|---|---|
| async | Coroutine 함수 정의 |
| await | Awaitable의 작업 완료 및 결과 대기 |

- async def로 함수를 정의한다고 해서 내부의 모든 작업이
  자동으로 비동기 처리되는 것은 아니다.
- await는 작업의 완료를 기다리며, 필요한 경우 실행을 일시 중단하고
  Event Loop에 실행 제어권을 반환한다.
- await는 비동기 처리를 지원하는 Awaitable에 사용해야 한다.

#### 동기 및 비동기 코드 비교

동기 코드:

```python
import time

def task(name):
    print(f"{name} 시작")
    time.sleep(3)
    print(f"{name} 완료")

task("A")
task("B")
```

예상 소요 시간: 약 6초

비동기 코드:

```python
import asyncio

async def task(name):
    print(f"{name} 시작")
    await asyncio.sleep(3)
    print(f"{name} 완료")

async def main():
    await asyncio.gather(
        task("A"),
        task("B")
    )

asyncio.run(main())
```

예상 소요 시간: 약 3초

asyncio.gather()를 활용하여 여러 Coroutine을 동시적으로 실행한다.

각 작업의 대기 시간은 동일하지만, 대기 시간을 중첩하여
전체 작업의 소요 시간을 줄일 수 있다.

### 4.7. 비동기 프로그래밍 시 주의 사항

#### 1. await 누락

잘못된 코드:

```python
async def main():
    asyncio.sleep(3)
```

올바른 코드:

```python
async def main():
    await asyncio.sleep(3)
```

Coroutine 함수를 호출하더라도 await하거나 별도로
실행을 예약하지 않으면 실제 작업이 수행되지 않는다.

#### 2. 비동기 함수 내부에서 Blocking 함수 사용

잘못된 코드:

```python
async def main():
    time.sleep(3)
```

올바른 코드:

```python
async def main():
    await asyncio.sleep(3)
```

async def 내부에서 Blocking 함수를 직접 실행하면
Event Loop가 차단되어 다른 Coroutine의 실행에도 영향을 준다.

#### 3. 모든 함수에 await를 사용하는 것은 아님

```python
import json

data = json.dumps({"name": "John"})
```

일반적인 동기 함수에는 await를 사용할 수 없다.

await 사용 여부는 해당 작업의 특성과 라이브러리의
비동기 지원 여부를 확인하여 결정해야 한다.

### 4.8. FastAPI의 동시성 처리

FastAPI는 동기 Handler와 비동기 Handler를 모두 지원한다.

#### 동기 Handler

```python
@app.get("/sync")
def sync_handler():
    time.sleep(3)
    return {"message": "Completed"}
```

- def를 사용하여 Handler를 정의한다.
- FastAPI는 일반적인 동기 Handler를 Thread Pool에서 실행한다.
- 동기 Handler를 사용하더라도 여러 요청을 처리할 수 있다.

#### 비동기 Handler

```python
@app.get("/async")
async def async_handler():
    await asyncio.sleep(3)
    return {"message": "Completed"}
```

- async def를 사용하여 Handler를 정의한다.
- Event Loop에서 Coroutine으로 실행된다.
- I/O 작업의 대기 시간 동안 다른 요청을 처리할 수 있다.

#### Thread Pool이란?

- 여러 Thread를 생성하고 관리하여 작업을 처리하는 구조이다.
- FastAPI는 동기 Handler를 Thread Pool에서 실행하여
  Event Loop가 직접 차단되는 것을 방지한다.
- Thread의 개수 및 시스템 자원에는 한계가 있다.

#### run_in_threadpool()

비동기 Handler 내부에서 동기 Blocking 함수를 실행해야 하는 경우,
run_in_threadpool()을 활용할 수 있다.

```python
from fastapi.concurrency import run_in_threadpool

def blocking_task():
    time.sleep(3)
    return "Completed"

@app.get("/task")
async def handler():
    result = await run_in_threadpool(blocking_task)
    return {"result": result}
```

동기 함수를 별도의 Thread에서 실행하여 Event Loop가
직접 차단되는 것을 방지한다.

다만 CPU-bound 작업의 연산 속도를 높이거나
무거운 연산의 자원 사용 문제를 해결하는 것은 아니다.

#### 동기 및 비동기 Handler 비교

| 구분 | def | async def |
|---|---|---|
| 실행 방식 | Thread Pool | Event Loop |
| 작업 형태 | 일반 함수 | Coroutine 함수 |
| 동시 요청 처리 | 가능 | 가능 |
| await 사용 | 불가능 | 가능 |
| 주요 활용 | 동기 라이브러리 사용 | 비동기 I/O 작업 |

#### Concurrency와 Parallelism

| 구분 | Concurrency | Parallelism |
|---|---|---|
| 의미 | 동시성 | 병렬성 |
| 특징 | 여러 작업의 진행 시간을 중첩하여 처리 | 여러 작업을 실제로 동시에 실행 |
| 예시 | Event Loop를 활용한 비동기 처리 | 여러 CPU Core를 활용한 연산 |

비동기 프로그래밍은 동시성을 확보하는 방법 중 하나이며,
반드시 여러 작업을 물리적으로 동시에 실행하는 것은 아니다.

### Key Takeaways

- 비동기 프로그래밍의 핵심은 대기 시간의 효율적인 활용이다.
- 대기 시간과 그동안 수행할 다른 작업이 존재해야 효과적이다.
- I/O-bound 작업은 비동기 처리에 적합하다.
- Event Loop는 Coroutine의 실행 및 재개를 관리한다.
- async def만으로 모든 작업이 비동기 처리되는 것은 아니다.
- await 누락 및 Blocking 함수 사용에 주의해야 한다.
- FastAPI는 동기 Handler와 비동기 Handler 모두 동시 요청 처리가 가능하다.
- 비동기 처리와 병렬 처리는 서로 다른 개념이다.

---

## 5. FastAPI 비동기 전환

### 5.1. 비동기 전환의 목적

FastAPI에서 Database 조회, 외부 API 호출 등의 I/O 작업은
작업이 완료될 때까지 대기 시간이 발생한다.

이러한 작업을 비동기로 전환하면 대기 시간 동안
Event Loop가 다른 사용자의 요청을 처리할 수 있다.

- I/O 대기 시간의 효율적인 활용
- 동시 요청 처리 효율 향상
- Thread 사용에 따른 자원 부담 감소

단, 비동기 전환이 개별 작업의 실행 속도를 반드시
향상시키는 것은 아니다.

### 5.2. 동기 코드에서 비동기 코드로 전환하는 순서

1. 작업의 특성 파악 (CPU-bound 또는 I/O-bound)
2. 사용 중인 라이브러리의 비동기 지원 여부 확인
3. 비동기 라이브러리 및 객체로 변경
4. 의존성 함수와 Handler를 async def로 변경
5. 비동기 작업에 await 적용
6. Blocking 함수가 남아 있는지 확인
7. API 기능 및 동시 요청 처리 테스트

#### 비동기 전환 흐름

```mermaid
flowchart TD
    A[기존 동기 코드 분석]
    A --> B{I/O-bound 작업인가?}
    B -->|Yes| C{비동기 지원 여부}
    B -->|No| D[연산 최적화 및 병렬 처리 고려]
    C -->|Yes| E[비동기 라이브러리 적용]
    C -->|No| F[Thread Pool 활용 등 검토]
    E --> G[async def 적용]
    G --> H[await 적용]
    H --> I[Blocking 코드 점검]
    I --> J[API 테스트]
```

### 5.3. Async SQLAlchemy

SQLAlchemy는 동기 방식뿐만 아니라 비동기 방식의
Database 연결 및 작업도 지원한다.

비동기 SQLAlchemy를 사용하기 위해서는 비동기를 지원하는
Database Driver가 필요하다.

#### 동기 및 비동기 구성 요소 비교

| 구성 요소 | 동기 | 비동기 |
|---|---|---|
| Engine | create_engine() | create_async_engine() |
| Session | Session | AsyncSession |
| Session Factory | sessionmaker() | async_sessionmaker() |
| Context Manager | with | async with |
| Handler | def | async def |
| I/O 작업 | 일반 함수 호출 | await 사용 |

#### Database Driver 비교

| Database | 동기 Driver | 비동기 Driver |
|---|---|---|
| SQLite | sqlite3 | aiosqlite |
| MySQL | pymysql | aiomysql |

#### 1. Engine 생성

동기:

```python
from sqlalchemy import create_engine

engine = create_engine("sqlite:///database.db")
```

비동기:

```python
from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine(
    "sqlite+aiosqlite:///database.db"
)
```

Database URL에 비동기를 지원하는 Driver를 지정한다.

#### 2. Session Factory 생성

Session Factory는 Session 객체를 생성하기 위한 객체이다.

동기:

```python
from sqlalchemy.orm import sessionmaker

SessionLocal = sessionmaker(bind=engine)
```

비동기:

```python
from sqlalchemy.ext.asyncio import async_sessionmaker

SessionLocal = async_sessionmaker(
    bind=engine,
    expire_on_commit=False
)
```

expire_on_commit=False는 commit 이후에도 객체의 기존
속성값에 접근할 수 있도록 하는 설정이다.

#### 3. Dependency Injection 변경

동기:

```python
def get_session():
    with SessionLocal() as session:
        yield session
```

비동기:

```python
async def get_session():
    async with SessionLocal() as session:
        yield session
```

- def → async def
- with → async with
- yield는 기존과 동일하게 사용한다.

async with를 사용하여 비동기 Session의 자원 정리 과정을
비동기 방식으로 처리할 수 있다.

### 5.4. await 적용 판단 기준

await는 비동기 작업의 완료를 기다리는 데 사용한다.

#### 판단 기준

1. 해당 작업에 대기 시간이 발생하는가?
2. Database 또는 외부 서버와 통신하는 작업인가?
3. 해당 함수 또는 메서드가 Awaitable을 반환하는가?

최종적으로 await 사용 가능 여부는 해당 함수 또는
라이브러리의 비동기 지원 여부에 따라 결정된다.

#### SQLAlchemy 메서드별 await 적용 여부

| 메서드 | await 필요 여부 | 이유 |
|---|---|---|
| create_async_engine() | X | Engine 객체 생성 |
| async_sessionmaker() | X | Session Factory 생성 |
| select() | X | 조회 구문 생성 |
| where() | X | 조회 조건 설정 |
| session.add() | X | 객체를 Session에 등록 |
| session.execute() | O | DB 작업 실행 |
| session.scalars() | O | DB 조회 실행 |
| session.get() | O | 객체 조회, 필요 시 DB 접근 |
| session.commit() | O | Transaction 확정 |
| session.refresh() | O | DB 데이터 조회 및 객체 갱신 |
| session.delete() | O | 삭제 등록 및 관련 DB 접근 가능 |
| session.flush() | O | 변경 사항을 DB에 전달 |
| session.rollback() | O | Transaction 취소 |
| session.close() | O | Session 자원 정리 |
| result.scalars() | X | 이미 반환된 조회 결과 처리 |
| result.scalar_one_or_none() | X | 이미 반환된 조회 결과 처리 |

※ 위 표는 AsyncSession 및 일반적인 버퍼링된 조회 결과를
기준으로 작성하였다.

#### 핵심 예시

```python
# 조회 구문 생성: DB 통신 없음
stmt = select(User).where(User.id == 1)

# 조회 실행: DB 통신 발생
result = await session.execute(stmt)

# 반환된 조회 결과 처리
user = result.scalar_one_or_none()
```

모든 코드에 await를 사용하는 것이 아니라,
실제로 비동기 처리를 지원하는 작업에 적용해야 한다.

### 5.5. 동기 API와 비동기 API 코드 비교

#### Read — 데이터 조회

동기:

```python
@app.get("/users/{user_id}")
def get_user(
    user_id: int,
    session: Session = Depends(get_session)
):
    stmt = select(User).where(User.id == user_id)
    result = session.execute(stmt)
    user = result.scalar_one_or_none()

    if user is None:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    return user
```

비동기:

```python
@app.get("/users/{user_id}")
async def get_user(
    user_id: int,
    session: AsyncSession = Depends(get_session)
):
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    user = result.scalar_one_or_none()

    if user is None:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    return user
```

#### Create — 데이터 생성

동기:

```python
user = User(name="John", age=30)

session.add(user)
session.commit()
session.refresh(user)
```

비동기:

```python
user = User(name="John", age=30)

session.add(user)
await session.commit()
await session.refresh(user)
```

#### Update — 데이터 수정

동기:

```python
user.age = 31

session.commit()
session.refresh(user)
```

비동기:

```python
user.age = 31

await session.commit()
await session.refresh(user)
```

#### Delete — 데이터 삭제

동기:

```python
session.delete(user)
session.commit()
```

비동기:

```python
await session.delete(user)
await session.commit()
```

※ Update 및 Delete는 대상 객체를 미리 조회하였다는
전제하에 작성하였다.

### 5.6. 비동기 FastAPI의 실행 흐름

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant F as FastAPI Event Loop
    participant D as Database

    A->>F: Request A
    F->>D: await DB Query A
    Note over F: Coroutine A 일시 중단

    B->>F: Request B
    F->>D: await DB Query B
    Note over F: Coroutine B 일시 중단

    D-->>F: Query A Result
    Note over F: Coroutine A 실행 재개
    F-->>A: Response A

    D-->>F: Query B Result
    Note over F: Coroutine B 실행 재개
    F-->>B: Response B
```

Database의 응답을 기다리는 동안 Event Loop는
다른 사용자의 요청을 처리할 수 있다.

### 5.7. 비동기 전환 시 주의 사항

- Handler에 async def만 적용한다고 해서 모든 작업이
  자동으로 비동기 처리되는 것은 아니다.
- 비동기를 지원하는 Database Driver를 사용해야 한다.
- await가 필요한 작업에서 await를 누락하지 않아야 한다.
- 비동기 Handler 내부에서 Blocking 함수를 직접 실행하지 않는다.
- 하나의 AsyncSession을 여러 동시 작업에서 공유하지 않는다.
- CPU-bound 작업은 비동기 전환만으로 해결되지 않는다.
- 동기 라이브러리를 사용해야 하는 경우
  run_in_threadpool() 등의 활용을 고려할 수 있다.

### Key Takeaways

- 비동기 전환의 목적은 I/O 대기 시간의 효율적인 활용이다.
- Engine, Session, Driver, Handler를 함께 고려해야 한다.
- await는 비동기 처리를 지원하는 Awaitable에 적용한다.
- 객체 생성이나 조회 구문 생성에는 일반적으로 await가 필요하지 않다.
- 비동기 전환은 개별 작업의 속도보다 전체 요청 처리 효율에
  중점을 둔다.

---

## 6. LLM Serving

### 6.1. LLM Serving이란?

- **LLM(Large Language Model):**
  - 대량의 텍스트 데이터를 학습한 거대 언어 모델이다.
  - 기본적으로 앞선 문맥을 바탕으로 다음 Token을 예측하고,
    이를 반복하여 응답을 생성한다.

- **LLM Serving:**
  - 학습된 LLM을 실행 환경에 배치하고, 사용자가 API 등을 통해
    모델의 추론 기능을 이용할 수 있도록 제공하는 과정이다.

- **Inference(추론):**
  - 학습이 완료된 모델에 새로운 데이터를 입력하여
    결과를 생성하는 과정이다.

#### Training vs. Inference vs. Serving

| 구분 | 의미 |
|---|---|
| Training | 데이터를 활용하여 모델을 학습시키는 과정 |
| Inference | 학습된 모델을 활용하여 결과를 생성하는 과정 |
| Serving | 모델의 추론 기능을 서비스 형태로 제공하는 과정 |

#### LLM Serving의 기본 구조

```mermaid
flowchart LR
    A[Client] -->|Request| B[FastAPI]
    B -->|Prompt| C[LLM]
    C -->|Inference Result| B
    B -->|Response| A
```

### 6.2. LLM과 Token

LLM은 문장을 단어 그대로 처리하는 것이 아니라,
Token이라는 단위로 분리하여 처리한다.

- **Token:** 모델이 텍스트를 처리하는 기본 단위
- **Tokenizer:** 텍스트를 Token으로 변환하거나 복원하는 도구
- **Tokenization:** 텍스트를 Token 단위로 분리하는 과정

Token은 단어 전체일 수도 있고, 단어의 일부 또는
문장 부호일 수도 있다.

#### LLM의 응답 생성 원리

1. 입력된 텍스트를 Token으로 변환한다.
2. 앞선 Token을 바탕으로 다음 Token의 확률을 계산한다.
3. 설정된 생성 방식에 따라 다음 Token을 선택한다.
4. 생성된 Token을 기존 문맥에 추가한다.
5. 종료 조건에 도달할 때까지 반복한다.

```mermaid
flowchart TD
    A[User Input] --> B[Tokenization]
    B --> C[LLM]
    C --> D[다음 Token 확률 계산]
    D --> E[Token 선택 및 추가]
    E --> F{종료 조건 충족?}
    F -->|No| C
    F -->|Yes| G[최종 응답 생성]
```

### 6.3. Hugging Face와 GGUF

#### Hugging Face

AI 모델, Dataset 및 관련 라이브러리를 공유하고
활용할 수 있는 플랫폼이다.

Hugging Face Hub를 통해 사전 학습된 모델을 다운로드하여
직접 실행하거나 서비스에 활용할 수 있다.

#### GGUF

- LLM의 가중치 및 관련 정보를 저장하는 파일 형식이다.
- llama.cpp 등의 추론 도구에서 활용된다.
- 양자화된 모델을 저장할 수 있어 제한된 하드웨어 환경에서도
  LLM을 실행하는 데 유용하다.

#### Quantization(양자화)

모델 가중치 등의 수치 표현 정밀도를 낮추어
모델의 크기와 메모리 사용량을 줄이는 기술이다.

- 모델 파일 크기 감소
- 메모리 사용량 감소
- 제한된 하드웨어에서 모델 실행 가능
- 양자화 수준에 따라 모델 성능 저하 가능

#### 실습 모델

- Model: Llama 3.2 1B Instruct
- Format: GGUF
- Quantization: Q4_K_M
- 실행 환경: Local CPU 기반 추론

#### 모델 다운로드

```bash
hf download bartowski/Llama-3.2-1B-Instruct-GGUF \
  Llama-3.2-1B-Instruct-Q4_K_M.gguf \
  --local-dir ./models
```

| 모델명 구성 | 의미 |
|---|---|
| Llama 3.2 | 모델 종류 및 버전 |
| 1B | 약 10억 개의 Parameter |
| Instruct | 사용자 지시를 수행하도록 추가 학습된 모델 |
| Q4_K_M | 4-bit 계열의 혼합 정밀도 양자화 방식 |
| GGUF | 모델 파일 형식 |

### 6.4. llama.cpp를 활용한 로컬 모델 실행

- **llama.cpp:** LLM을 다양한 하드웨어 환경에서 효율적으로
  실행할 수 있도록 개발된 추론 엔진이다.

- **llama-cpp-python:** Python에서 llama.cpp의 기능을
  사용할 수 있도록 제공하는 Python Binding이다.

#### 라이브러리 설치

```bash
pip install llama-cpp-python
```

#### 모델 로딩

```python
from llama_cpp import Llama

llm = Llama(
    model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
    n_ctx=4096,
    n_threads=2,
    verbose=False,
    chat_format="llama-3"
)
```

#### 주요 설정값

| Parameter | 역할 |
|---|---|
| model_path | 모델 파일의 경로 |
| n_ctx | 모델이 처리할 수 있도록 설정한 Context 크기 |
| n_threads | 추론에 사용할 CPU Thread 수 |
| verbose | 상세 실행 로그 출력 여부 |
| chat_format | 모델에 적용할 대화 형식 |
| max_tokens | 생성할 최대 Token 수 |
| temperature | Token 선택의 무작위성을 조절하는 설정값 |

max_tokens와 temperature는 모델 로딩 단계가 아닌
응답 생성 단계에서 설정할 수 있다.

#### Temperature

- 낮은 값: 상대적으로 일관되고 예측 가능한 응답
- 높은 값: 상대적으로 다양하고 무작위성이 높은 응답

Temperature가 낮다고 해서 응답의 정확성이
반드시 보장되는 것은 아니다.

### 6.5. Prompt의 구성

Prompt는 LLM에 전달하는 입력 정보이며,
Chat 기반 LLM에서는 메시지의 역할(Role)을 구분한다.

| Role | 역할 |
|---|---|
| system | 모델의 역할, 행동 규칙 및 응답 방향 설정 |
| user | 사용자의 질문 또는 요청 |
| assistant | 모델이 생성한 응답 및 이전 대화 내용 |

#### Prompt 구성 예시

```python
SYSTEM_PROMPT = (
    "You are a concise assistant. "
    "Always reply in the same language as the user's input."
)

USER_PROMPT = "Python이 뭐야?"

messages = [
    {
        "role": "system",
        "content": SYSTEM_PROMPT
    },
    {
        "role": "user",
        "content": USER_PROMPT
    }
]
```

#### 모델 추론

```python
response = llm.create_chat_completion(
    messages=messages,
    max_tokens=256,
    temperature=0.7
)

answer = response["choices"][0]["message"]["content"]

print(answer)
```

모델의 전체 응답 객체에서 실제 생성된 텍스트를
추출하여 사용할 수 있다.

### 6.6. FastAPI Lifespan과 모델 로딩

LLM은 모델 파일의 크기가 크고 메모리에 로딩하는 과정에서
시간과 시스템 자원이 소요될 수 있다.

따라서 API 요청이 들어올 때마다 모델을 로딩하는 것은
비효율적이다.

#### Lifespan이란?

FastAPI 애플리케이션의 시작 및 종료 시점에
수행할 작업을 관리하는 기능이다.

- 서버 시작 시: 모델 로딩, 자원 초기화
- 서버 실행 중: 로딩된 모델 재사용
- 서버 종료 시: 자원 정리

#### 구현 예시

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from llama_cpp import Llama

@asynccontextmanager
async def lifespan(app: FastAPI):

    # 서버 시작 시 모델 로딩
    app.state.llm = Llama(
        model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
        n_ctx=4096,
        n_threads=2,
        verbose=False,
        chat_format="llama-3"
    )

    yield

    # 서버 종료 시 자원 정리
    app.state.llm.close()

app = FastAPI(lifespan=lifespan)
```

#### app.state

FastAPI 애플리케이션에서 공통으로 사용할 객체를
저장할 수 있는 공간이다.

app.state.llm에 모델을 저장하면 각 API Handler에서
이미 로딩된 모델에 접근할 수 있다.

#### Lifespan 실행 흐름

```mermaid
flowchart TD
    A[FastAPI 서버 시작]
    A --> B[Lifespan 실행]
    B --> C[LLM 로딩]
    C --> D[app.state.llm 저장]
    D --> E[yield]
    E --> F[API 요청 처리 및 모델 재사용]
    F --> G[서버 종료]
    G --> H[yield 이후 코드 실행]
    H --> I[모델 자원 정리]
```

모델은 일반적으로 애플리케이션 프로세스마다 한 번 로딩된다.
여러 서버 프로세스를 실행하면 각 프로세스에서
별도로 모델을 로딩할 수 있다.

### 6.7. LLM 추론 API 구현

FastAPI를 활용하여 사용자의 Prompt를 전달받고,
LLM의 추론 결과를 반환하는 API를 구현할 수 있다.

#### 구현 예시

```python
from fastapi import Request, Body

SYSTEM_PROMPT = (
    "You are a concise assistant. "
    "Always reply in the same language as the user's input."
)

@app.post("/chats")
def chat_handler(
    request: Request,
    user_prompt: str = Body(embed=True)
):

    # Lifespan에서 로딩한 모델 가져오기
    llm = request.app.state.llm

    # Prompt 구성
    messages = [
        {
            "role": "system",
            "content": SYSTEM_PROMPT
        },
        {
            "role": "user",
            "content": user_prompt
        }
    ]

    # 모델 추론
    response = llm.create_chat_completion(
        messages=messages,
        max_tokens=256,
        temperature=0.7
    )

    # 응답 텍스트 추출
    answer = response["choices"][0]["message"]["content"]

    return {"answer": answer}
```

#### 주요 구성 요소

| 구성 요소 | 역할 |
|---|---|
| Request | 현재 요청 및 애플리케이션 객체에 접근 |
| Body(embed=True) | JSON 객체 형태로 Request Body 전달받기 |
| request.app.state.llm | 미리 로딩된 모델에 접근 |
| create_chat_completion() | Chat 형식의 모델 추론 실행 |
| response | 모델이 생성한 응답 객체 |

#### Request 예시

```json
{
    "user_prompt": "Python이 뭐야?"
}
```

#### Response 예시

```json
{
    "answer": "Python은 프로그래밍 언어입니다."
}
```

#### API 실행 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant F as FastAPI
    participant L as LLM

    C->>F: POST /chats
    Note over F: User Prompt 수신
    Note over F: app.state.llm 접근
    F->>L: System Prompt + User Prompt
    Note over L: Inference
    L-->>F: 생성된 응답
    Note over F: 응답 텍스트 추출
    F-->>C: JSON Response
```

### 6.8. 대화 문맥(Context) 관리

LLM은 기본적으로 현재 추론 요청에 전달된 정보를
바탕으로 응답을 생성한다.

이전 대화 내용을 별도로 전달하지 않으면
모델이 이전 질문과 답변을 기억하지 못할 수 있다.

#### Context란?

모델이 응답을 생성할 때 참고할 수 있도록
입력으로 제공되는 정보이다.

- System Prompt
- 이전 User Message
- 이전 Assistant Message
- 현재 User Message

#### Context 관리 예시

```python
context = [
    {
        "role": "system",
        "content": SYSTEM_PROMPT
    }
]

# 사용자 질문 추가
context.append({
    "role": "user",
    "content": user_prompt
})

# 이전 대화 내용을 포함하여 추론
response = llm.create_chat_completion(
    messages=context,
    max_tokens=256
)

answer = response["choices"][0]["message"]["content"]

# 모델의 응답을 Context에 추가
context.append({
    "role": "assistant",
    "content": answer
})
```

위 코드는 단일 사용자 대화의 개념을 설명하기 위한 예시이다.

실제 다중 사용자 서비스에서는 사용자 또는 Session별로
Context를 분리하여 관리해야 한다.

#### Context Window

모델이 한 번의 추론 과정에서 처리할 수 있는
Token 범위를 의미한다.

대화가 길어질수록 Context에 포함되는 Token의 수가 증가한다.

따라서 다음과 같은 관리 방법을 고려해야 한다.

- 최근 대화 내용만 유지
- 이전 대화 내용 요약
- 불필요한 정보 제거
- 사용자별 대화 기록 관리

### 6.9. 로컬 LLM Serving의 한계

로컬 LLM을 직접 실행하는 경우 모델 추론에
CPU 또는 GPU 연산 자원이 필요하다.

특히 CPU 기반 LLM 추론은 CPU-bound 작업에 해당한다.

- 모델 로딩에 시간 및 메모리 필요
- 추론 과정에서 높은 연산 자원 사용
- 다수의 동시 추론 요청 처리에 한계
- 전체 응답 생성이 완료될 때까지 사용자 대기 발생

FastAPI를 비동기로 전환한다고 해서 LLM 자체의
추론 속도가 빨라지는 것은 아니다.

사용자의 응답 대기 경험을 개선하기 위해 Streaming을
활용할 수 있으며, 동시 추론 처리 문제는 별도의
시스템 아키텍처 설계를 통해 해결할 수 있다.

### Key Takeaways

- LLM Serving은 학습된 모델의 추론 기능을 서비스로 제공하는 과정이다.
- LLM은 Token 단위로 다음 Token을 예측하며 응답을 생성한다.
- Hugging Face를 통해 사전 학습된 모델을 다운로드할 수 있다.
- GGUF 및 Quantization을 활용하여 제한된 하드웨어에서도
  LLM을 실행할 수 있다.
- llama-cpp-python을 통해 Python에서 로컬 LLM을 실행할 수 있다.
- Lifespan을 활용하면 서버 시작 시 모델을 로딩하고 재사용할 수 있다.
- System, User, Assistant Role을 활용하여 Prompt를 구성한다.
- 연속적인 대화를 위해서는 별도의 Context 관리가 필요하다.
- 로컬 LLM 추론의 연산 병목은 비동기 처리만으로 해결되지 않는다.

---

## 7. Generator & Streaming

### 7.1. Streaming의 목적

일반적인 LLM 추론 API에서는 모델의 전체 응답이 생성된 후
사용자에게 결과를 반환한다.

그러나 LLM은 Token을 순차적으로 생성하므로,
전체 응답이 완성될 때까지 사용자가 기다려야 한다.

Streaming은 생성되는 데이터를 순차적으로 사용자에게
전달하는 방식이다.

#### Streaming의 장점

- 첫 응답을 받기까지의 대기 시간 감소
- 응답 생성 과정을 실시간으로 확인 가능
- 사용자 경험(User Experience) 향상
- 전체 데이터를 한 번에 전달할 필요가 없음

Streaming은 모델 자체의 추론 속도를 높이는 것이 아니라,
사용자가 응답을 전달받는 방식을 개선하는 것이다.

#### Non-streaming vs. Streaming

| 구분 | Non-streaming | Streaming |
|---|---|---|
| 응답 시점 | 전체 응답 생성 완료 후 | 데이터가 생성되는 시점부터 |
| 전달 방식 | 한 번에 전달 | 순차적으로 전달 |
| 사용자 대기 | 상대적으로 길다 | 첫 응답까지의 대기가 짧다 |
| 응답 확인 | 완성된 결과 | 생성 중인 결과 |
| 대표 사례 | 일반 JSON API | LLM Chatbot |

### 7.2. 일반 함수와 Generator 함수의 차이

#### 일반 함수

일반 함수는 호출 시 함수 내부의 코드를 실행하고,
return을 통해 결과를 반환한 후 실행을 종료한다.

```python
def normal_function():
    return [1, 2, 3]

result = normal_function()

print(result)
```

실행 결과:

```text
[1, 2, 3]
```

#### Generator 함수

Generator는 데이터를 한 번에 반환하지 않고,
필요한 시점에 순차적으로 생성할 수 있는 객체이다.

Python에서는 yield를 포함한 함수를 통해
Generator를 생성할 수 있다.

```python
def generator_function():
    yield 1
    yield 2
    yield 3

generator = generator_function()
```

Generator 함수를 호출하면 Generator 객체가 생성되며,
함수 내부의 코드는 아직 실행되지 않는다.

Generator 객체를 순회하거나 next()를 호출하면
함수 내부의 코드가 실행된다.

| 구분 | 일반 함수 | Generator 함수 |
|---|---|---|
| 주요 키워드 | return | yield |
| 함수 호출 시 | 함수 실행 | Generator 객체 생성 |
| 결과 전달 | 일반적으로 한 번 | 순차적으로 여러 번 가능 |
| 실행 상태 | 반환 후 종료 | 일시 중단 및 재개 가능 |
| 데이터 생성 | 즉시 계산 | 필요한 시점에 생성 가능 |

### 7.3. return과 yield

#### return

- 함수의 실행 결과를 반환한다.
- 함수의 실행을 종료한다.

#### yield

- 현재 생성된 값을 반환한다.
- 함수의 실행을 일시 중단한다.
- 현재 실행 위치와 지역 변수 등의 상태를 유지한다.
- 다음 실행 요청 시 중단된 위치부터 실행을 재개한다.

#### 코드 예시

```python
def generator_function():
    print("Start")

    yield 1

    print("Resume")

    yield 2

    print("End")
```

Generator는 yield에 도달할 때마다 값을 전달하고,
다음 실행 요청이 있을 때까지 대기한다.

### 7.4. next()와 StopIteration

#### next()

Generator 객체에서 다음 값을 가져오는 함수이다.

```python
def generator_function():
    yield 1
    yield 2
    yield 3

generator = generator_function()

print(next(generator))
print(next(generator))
print(next(generator))
```

실행 결과:

```text
1
2
3
```

#### StopIteration

Generator에서 더 이상 생성할 값이 없을 때
발생하는 예외이다.

```python
next(generator)
```

위 Generator에서 next()를 네 번째 호출하면
StopIteration 예외가 발생한다.

#### for문을 활용한 Generator 실행

```python
for value in generator_function():
    print(value)
```

for문은 내부적으로 Iterator의 다음 값을 반복적으로 가져오며,
StopIteration이 발생하면 반복을 종료한다.

따라서 개발자가 next()를 직접 반복 호출하거나
StopIteration을 직접 처리하지 않아도 된다.

#### Generator 실행 흐름

```mermaid
flowchart TD
    A[Generator 함수 호출]
    A --> B[Generator 객체 생성]
    B --> C[next 호출]
    C --> D[함수 실행 또는 재개]
    D --> E{yield 도달?}
    E -->|Yes| F[값 반환 및 실행 일시 중단]
    F --> C
    E -->|함수 종료| G[StopIteration]
    G --> H[반복 종료]
```

### 7.5. FastAPI StreamingResponse

StreamingResponse는 Generator 또는 Iterator 등을 활용하여
데이터를 순차적으로 Client에게 전달할 수 있도록
FastAPI에서 제공하는 응답 방식이다.

#### 기본 구현

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import time

app = FastAPI()

def generate_data():
    for i in range(5):
        yield f"Data {i}\n"
        time.sleep(1)

@app.get("/stream")
def stream_handler():
    return StreamingResponse(
        generate_data(),
        media_type="text/plain"
    )
```

#### 주요 구성 요소

| 구성 요소 | 역할 |
|---|---|
| generate_data() | Generator 객체 생성 |
| yield | 생성된 데이터를 순차적으로 전달 |
| StreamingResponse | Generator를 순회하며 HTTP 응답 전달 |
| media_type | 응답 데이터의 형식 지정 |

StreamingResponse는 Generator의 값을 순차적으로 가져와
Client에게 전달한다.

Generator의 실행이 종료되면 Streaming 응답도 종료된다.

#### 실행 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant F as FastAPI
    participant G as Generator

    C->>F: HTTP Request
    F->>G: Generator 객체 생성
    F-->>C: HTTP Response 시작

    loop Generator 실행
        F->>G: 다음 값 요청
        G-->>F: yield Data
        F-->>C: Data Chunk 전달
    end

    G-->>F: Generator 종료
    F-->>C: Streaming 종료
```

#### LLM Streaming 구현

llama-cpp-python에서는 create_chat_completion()에
stream=True를 설정하여 생성되는 응답을
순차적으로 전달받을 수 있다.

```python
response = llm.create_chat_completion(
    messages=messages,
    max_tokens=256,
    temperature=0.7,
    stream=True
)

for chunk in response:
    token = chunk["choices"][0]["delta"].get("content")

    if token:
        print(token, end="", flush=True)
```

#### Non-streaming과 Streaming의 응답 구조 비교

Non-streaming:

```python
answer = response["choices"][0]["message"]["content"]
```

Streaming:

```python
token = chunk["choices"][0]["delta"].get("content")
```

| 구분 | message | delta |
|---|---|---|
| 사용 방식 | Non-streaming | Streaming |
| 포함 정보 | 완성된 메시지 | 새롭게 생성된 메시지 일부 |
| 데이터 추출 | 전체 응답 | 순차적으로 생성된 응답 조각 |

Streaming에서 전달되는 Chunk는 반드시 하나의 Token과
일치하는 것은 아니다. 여러 Token 또는 텍스트가 없는
제어 정보를 포함할 수도 있다.

#### FastAPI와 LLM Streaming 연동

```python
from fastapi import Request, Body
from fastapi.responses import StreamingResponse

@app.post("/chats")
def chat_handler(
    request: Request,
    user_prompt: str = Body(embed=True)
):
    llm = request.app.state.llm

    messages = [
        {
            "role": "system",
            "content": SYSTEM_PROMPT
        },
        {
            "role": "user",
            "content": user_prompt
        }
    ]

    def event_generator():

        response = llm.create_chat_completion(
            messages=messages,
            max_tokens=256,
            temperature=0.7,
            stream=True
        )

        for chunk in response:
            token = chunk["choices"][0]["delta"].get("content")

            if token:
                yield token

    return StreamingResponse(
        event_generator(),
        media_type="text/plain"
    )
```

#### LLM Streaming 실행 흐름

```mermaid
flowchart LR
    A[Client] -->|User Prompt| B[FastAPI]
    B --> C[LLM Inference]
    C -->|생성된 Chunk| D[Generator]
    D -->|yield| E[StreamingResponse]
    E -->|순차적 응답 전달| A
```

### 7.6. curl을 활용한 Streaming 테스트

Swagger UI에서는 Streaming 응답이 생성되는 과정을
실시간으로 확인하기 어려울 수 있다.

따라서 Terminal에서 curl을 활용하여 테스트할 수 있다.

#### 서버 실행

```bash
fastapi dev main.py
```

#### Streaming API 테스트

```bash
curl -N -X POST http://127.0.0.1:8000/chats \
  -H "Content-Type: application/json" \
  -d '{"user_prompt": "Python이 뭐야?"}'
```

#### 주요 옵션

| 옵션 | 역할 |
|---|---|
| -N | curl의 출력 Buffering 비활성화 |
| -X POST | HTTP Method를 POST로 지정 |
| -H | HTTP Header 설정 |
| -d | Request Body 전달 |

Buffering이란 데이터를 일정량 모아두었다가
한 번에 처리하거나 전달하는 방식이다.

curl의 -N 옵션을 사용하면 수신한 데이터를
출력 Buffer에 모아두지 않고 바로 확인할 수 있다.

단, -N 옵션이 서버 또는 네트워크의 모든 Buffering을
제거하는 것은 아니다.

### 7.7. Async Generator와 async for

일반 Generator는 동기 방식으로 데이터를 생성한다.

그러나 데이터를 생성하거나 전달받는 과정에
외부 API 호출 등의 I/O 대기가 발생한다면
Async Generator를 활용할 수 있다.

#### Async Generator란?

- async def와 yield를 함께 사용하는 Generator 함수이다.
- 내부에서 await를 사용할 수 있다.
- 비동기 작업의 대기 시간 동안 Event Loop가
  다른 Coroutine을 실행할 수 있도록 한다.

#### 일반 Generator

```python
import time

def generate_data():
    for i in range(5):
        time.sleep(1)
        yield f"Data {i}\n"
```

#### Async Generator

```python
import asyncio

async def generate_data():
    for i in range(5):
        await asyncio.sleep(1)
        yield f"Data {i}\n"
```

#### async for

Async Generator 또는 Async Iterator에서
값을 순차적으로 가져오기 위해 사용한다.

```python
async def main():
    async for data in generate_data():
        print(data)

asyncio.run(main())
```

#### 일반 Generator와 Async Generator 비교

| 구분 | Generator | Async Generator |
|---|---|---|
| 함수 정의 | def | async def |
| 값 전달 | yield | yield |
| await 사용 | 불가능 | 가능 |
| 반복 처리 | for | async for |
| 다음 값 요청 | next() | await anext() |
| 종료 예외 | StopIteration | StopAsyncIteration |

#### FastAPI Async Streaming 구현

```python
import asyncio
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def event_generator():
    for i in range(5):
        await asyncio.sleep(1)
        yield f"Data {i}\n"

@app.get("/stream")
async def stream_handler():
    return StreamingResponse(
        event_generator(),
        media_type="text/plain"
    )
```

StreamingResponse는 일반 Generator와
Async Generator를 모두 처리할 수 있다.

event_generator()를 호출하면 Async Generator 객체가
생성되므로 함수 호출 자체에는 await를 사용하지 않는다.

StreamingResponse가 내부적으로 Async Generator를
비동기 방식으로 순회한다.

### 7.8. Streaming과 비동기 프로그래밍의 관계

Streaming과 비동기 프로그래밍은 서로 다른 개념이다.

| 구분 | Streaming | Asynchronous |
|---|---|---|
| 목적 | 데이터를 순차적으로 전달 | 대기 시간의 효율적인 활용 |
| 해결 문제 | 전체 응답 생성까지의 대기 | 작업 대기로 인한 실행 흐름 차단 |
| 주요 기술 | Generator, yield | async, await |
| 함께 사용 | 가능 | 가능 |

- Streaming은 동기 방식으로도 구현할 수 있다.
- 비동기 API가 반드시 Streaming을 사용하는 것은 아니다.
- Async Generator를 활용하면 비동기 처리와
  Streaming을 함께 구현할 수 있다.

단, CPU-bound 작업을 Async Generator로 변경한다고 해서
모델의 추론 속도가 빨라지거나 연산 병목이 해결되는 것은 아니다.

### Key Takeaways

- Streaming은 생성되는 데이터를 순차적으로 전달하는 방식이다.
- Generator는 데이터를 필요한 시점에 생성할 수 있다.
- return은 함수의 실행을 종료하고, yield는 실행 상태를 유지한다.
- next()를 통해 Generator의 실행을 재개할 수 있다.
- StopIteration은 Iterator의 종료를 의미한다.
- StreamingResponse를 활용하여 FastAPI에서 Streaming을 구현할 수 있다.
- stream=True를 활용하여 LLM 응답을 순차적으로 전달받을 수 있다.
- Async Generator는 async def와 yield를 함께 사용한다.
- Streaming과 비동기 프로그래밍은 서로 다른 문제를 해결하는 기술이다.

---

## 8. OpenAI API 연동

### 8.1. 로컬 LLM과 외부 LLM API의 차이

앞선 실습에서는 Hugging Face에서 모델을 다운로드하고
llama-cpp-python을 활용하여 직접 모델을 실행하였다.

외부 LLM API를 활용하면 모델을 직접 다운로드하거나
로딩하지 않고도 추론 결과를 제공받을 수 있다.

| 구분 | 로컬 LLM | 외부 LLM API |
|---|---|---|
| 모델 실행 위치 | 자체 실행 환경 | 외부 서버 |
| 모델 다운로드 | 필요 | 불필요 |
| 모델 로딩 | 직접 수행 | 서비스 제공자가 관리 |
| 추론 연산 | 자체 CPU/GPU | 외부 서버의 연산 자원 |
| 인터넷 연결 | 추론 시 필수 아님 | 필요 |
| 주요 비용 | 하드웨어 및 운영 비용 | API 사용 비용 |
| FastAPI의 주요 작업 | 모델 추론 | 외부 API 통신 |
| 작업 특성 | CPU/GPU-bound | I/O-bound |
| 데이터 관리 | 자체 환경에서 관리 가능 | 외부 서버로 데이터 전송 |

#### 로컬 LLM Serving 구조

```mermaid
flowchart LR
    A[Client] <--> B[FastAPI]
    subgraph Local Server
        B <--> C[Local LLM]
    end
```

#### 외부 LLM API 활용 구조

```mermaid
flowchart LR
    A[Client] <--> B[FastAPI]
    B <-->|HTTP Request / Response| C[OpenAI API]
    subgraph External Server
        C <--> D[LLM]
    end
```

외부 LLM API를 사용하는 경우 FastAPI 서버에서
모델 추론을 직접 수행하지 않는다.

대신 외부 서버에 요청을 전달하고 응답을 기다린다.

### 8.2. API Key 및 환경변수 관리

#### API Key란?

외부 API 서비스를 이용할 때 요청을 인증하고
사용 권한을 확인하기 위한 인증 정보이다.

API Key는 외부에 노출되지 않도록 관리해야 한다.

#### 라이브러리 설치

```bash
pip install openai python-dotenv
```

#### .env 파일

환경변수를 별도로 저장하기 위한 파일이다.

```text
OPENAI_API_KEY=your_api_key
```

#### 환경변수 불러오기

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("OPENAI_API_KEY")
```

| 구성 요소 | 역할 |
|---|---|
| .env | 환경변수 저장 |
| load_dotenv() | .env 파일의 환경변수 불러오기 |
| os.getenv() | 지정된 환경변수의 값 가져오기 |
| .gitignore | Git 추적 대상에서 특정 파일 제외 |

#### .gitignore 설정

```text
.env
.venv/
__pycache__/
```

API Key를 코드에 직접 작성하거나 GitHub에 업로드하지 않는다.

이미 Git에 등록된 파일은 .gitignore에 추가하는 것만으로
기존 Git 추적 및 Commit 기록에서 제거되지 않는다.

API Key가 노출되었다면 해당 Key를 폐기하고 재발급해야 한다.

### 8.3. OpenAI와 AsyncOpenAI

OpenAI Python SDK는 동기 및 비동기 방식의
API 호출을 지원한다.

| 구분 | OpenAI | AsyncOpenAI |
|---|---|---|
| 처리 방식 | 동기 | 비동기 |
| Client 생성 | OpenAI() | AsyncOpenAI() |
| API 호출 | 일반 함수 호출 | await 사용 |
| 응답 대기 | 현재 Thread 차단 | 다른 Coroutine 실행 가능 |
| FastAPI Handler | def | async def |

#### 동기 방식

```python
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=[
        {
            "role": "user",
            "content": "Python이 뭐야?"
        }
    ]
)

answer = response.choices[0].message.content

print(answer)
```

#### 비동기 방식

```python
from openai import AsyncOpenAI
from dotenv import load_dotenv

load_dotenv()

client = AsyncOpenAI()

async def generate_answer(user_prompt: str):

    response = await client.chat.completions.create(
        model="gpt-4.1-mini",
        messages=[
            {
                "role": "user",
                "content": user_prompt
            }
        ]
    )

    return response.choices[0].message.content
```

#### await 적용 여부

| 코드 | await 필요 여부 | 이유 |
|---|---|---|
| AsyncOpenAI() | X | Client 객체 생성 |
| messages 구성 | X | Python 객체 생성 |
| client.chat.completions.create() | O | 외부 API 통신 |
| response.choices[0].message.content | X | 반환된 응답에서 데이터 추출 |

AsyncOpenAI 객체를 생성하는 것 자체에는 await가 필요하지 않다.

외부 API에 요청을 전달하고 응답을 기다리는 작업에
await를 적용한다.

#### FastAPI 연동

```python
from fastapi import FastAPI, Body
from openai import AsyncOpenAI
from dotenv import load_dotenv

load_dotenv()

app = FastAPI()
client = AsyncOpenAI()

@app.post("/chats")
async def chat_handler(
    user_prompt: str = Body(embed=True)
):
    response = await client.chat.completions.create(
        model="gpt-4.1-mini",
        messages=[
            {
                "role": "user",
                "content": user_prompt
            }
        ]
    )

    answer = response.choices[0].message.content

    return {"answer": answer}
```

### 8.4. Pydantic을 활용한 구조화된 응답

LLM은 기본적으로 자연어 형태의 응답을 생성한다.

그러나 실제 서비스에서는 모델의 응답을 일정한 구조로
전달받아 후속 처리에 활용해야 할 수 있다.

#### Structured Outputs란?

LLM의 응답이 사전에 정의한 Schema를 따르도록
생성하는 기능이다.

#### 사용 목적

- 응답 데이터 구조의 일관성 확보
- 응답 데이터의 타입 검증
- 후속 데이터 처리 및 자동화
- Database 저장 및 다른 시스템과의 연동

#### Pydantic Model 정의

```python
from pydantic import BaseModel

class OpenAIResponse(BaseModel):
    result: str
    keywords: list[str]
    confidence: float
```

| Field | Type | 의미 |
|---|---|---|
| result | str | 모델의 답변 |
| keywords | list[str] | 주요 키워드 |
| confidence | float | 모델이 생성한 신뢰도 관련 수치 |

#### Structured Outputs 구현

```python
@app.post("/structured-chat", response_model=OpenAIResponse)
async def structured_chat_handler(
    user_prompt: str = Body(embed=True)
):

    response = await client.chat.completions.parse(
        model="gpt-4.1-mini",
        messages=[
            {
                "role": "system",
                "content": (
                    "Answer the question and provide keywords "
                    "and a self-assessed confidence score."
                )
            },
            {
                "role": "user",
                "content": user_prompt
            }
        ],
        response_format=OpenAIResponse
    )

    message = response.choices[0].message

    if message.parsed is None:
        raise HTTPException(
            status_code=502,
            detail="Structured response unavailable"
        )

    return message.parsed
```

※ HTTPException은 fastapi에서 import해야 한다.

#### 응답 예시

```json
{
    "result": "Python은 범용 프로그래밍 언어입니다.",
    "keywords": [
        "Python",
        "Programming",
        "Language"
    ],
    "confidence": 0.95
}
```

#### Pydantic의 활용 영역 비교

| 활용 영역 | 역할 |
|---|---|
| FastAPI Request Model | 사용자 입력 데이터 검증 |
| FastAPI Response Model | API 응답 데이터 구조 정의 및 검증 |
| LLM Structured Outputs | 모델이 생성할 응답의 Schema 정의 |

Structured Outputs는 데이터 구조의 일관성을 확보하는 데
유용하지만, 응답 내용의 사실적 정확성을 보장하지 않는다.

또한 모델이 직접 생성한 confidence 값은 실제로 검증되거나
보정된 신뢰도 또는 정답 확률을 의미하지 않는다.

### 8.5. OpenAI API Streaming 구현

OpenAI API에서도 stream=True를 활용하여
생성되는 응답을 순차적으로 전달받을 수 있다.

외부 API 호출은 I/O-bound 작업이므로 Async Generator와
async for를 활용하여 비동기 Streaming을 구현할 수 있다.

#### 구현 예시

```python
from fastapi import FastAPI, Body
from fastapi.responses import StreamingResponse
from openai import AsyncOpenAI
from dotenv import load_dotenv

load_dotenv()

app = FastAPI()
client = AsyncOpenAI()

@app.post("/chats")
async def chat_handler(
    user_prompt: str = Body(embed=True)
):

    async def event_generator():

        stream = await client.chat.completions.create(
            model="gpt-4.1-mini",
            messages=[
                {
                    "role": "user",
                    "content": user_prompt
                }
            ],
            stream=True
        )

        async with stream:
            async for chunk in stream:

                if not chunk.choices:
                    continue

                token = chunk.choices[0].delta.content

                if token:
                    yield token

    return StreamingResponse(
        event_generator(),
        media_type="text/plain"
    )
```

#### 주요 구성 요소

| 구성 요소 | 역할 |
|---|---|
| AsyncOpenAI | 비동기 API Client |
| await | 외부 API 요청 및 응답 대기 |
| stream=True | Streaming 응답 요청 |
| async with | Stream 자원 관리 |
| async for | 비동기 Stream 순회 |
| delta.content | 새롭게 전달된 응답 텍스트 |
| yield | 생성된 응답 조각 전달 |
| StreamingResponse | Client에게 순차적으로 응답 전달 |

#### 로컬 LLM과 OpenAI Streaming 코드 비교

로컬 LLM:

```python
stream = llm.create_chat_completion(
    messages=messages,
    stream=True
)

for chunk in stream:
    token = chunk["choices"][0]["delta"].get("content")

    if token:
        yield token
```

OpenAI API:

```python
stream = await client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=messages,
    stream=True
)

async with stream:
    async for chunk in stream:
        if not chunk.choices:
            continue

        token = chunk.choices[0].delta.content

        if token:
            yield token
```

| 구분 | 로컬 LLM | OpenAI API |
|---|---|---|
| 추론 요청 | create_chat_completion() | chat.completions.create() |
| 작업 방식 | 동기 | 비동기 Client 사용 |
| await | 미사용 | 사용 |
| 반복문 | for | async for |
| 응답 객체 접근 | Dictionary | SDK 객체의 Attribute |
| 응답 전달 | yield | yield |

#### Streaming 실행 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant F as FastAPI
    participant O as OpenAI API

    C->>F: User Prompt
    F->>O: await API Request

    Note over F: 대기 중 다른 요청 처리 가능

    loop Streaming
        O-->>F: Response Chunk
        Note over F: async for 및 yield
        F-->>C: Response Chunk
    end

    O-->>F: Stream 종료
    F-->>C: HTTP Response 종료
```

#### curl 테스트

```bash
curl -N -X POST http://127.0.0.1:8000/chats \
  -H "Content-Type: application/json" \
  -d '{"user_prompt": "Python이 뭐야?"}'
```

### 8.6. 로컬 LLM 추론과 외부 API 호출의 작업 특성

#### 로컬 LLM 추론

FastAPI가 실행되는 환경에서 모델 추론을 직접 수행한다.

- CPU 또는 GPU 연산 자원 사용
- 모델 로딩 및 메모리 관리 필요
- 연산 자원이 주요 병목이 될 수 있음
- 비동기 전환만으로 연산 병목 해결 불가능

#### 외부 LLM API 호출

모델 추론은 외부 서버에서 수행된다.

FastAPI는 외부 서버에 요청을 전달하고
응답을 기다리는 역할을 수행한다.

- Network 통신 및 응답 대기 발생
- FastAPI 관점에서 I/O-bound 작업
- AsyncOpenAI를 활용한 비동기 처리 가능
- 응답 대기 시간 동안 다른 API 요청 처리 가능

#### 작업 특성에 따른 해결 방향

| 구분 | 로컬 LLM 추론 | 외부 LLM API |
|---|---|---|
| 주요 병목 | CPU/GPU 연산 | Network 및 응답 대기 |
| 비동기 처리 효과 | 연산 병목 해결에는 제한적 | 대기 시간 활용에 효과적 |
| 주요 해결 방향 | 연산 최적화, 모델 및 Worker 관리 | async, await |
| Streaming | 가능 | 가능 |

외부 LLM API를 비동기로 호출하더라도 외부 서버의
추론 속도 자체가 빨라지는 것은 아니다.

FastAPI 서버의 대기 시간을 효율적으로 활용하는 것이
비동기 처리의 주요 목적이다.

### 8.7. 외부 LLM API 활용 시 고려 사항

- API Key 보안 관리
- Token 사용량 및 API 호출 비용
- Context Window 관리
- Rate Limit 및 Timeout
- API 호출 실패 및 예외 처리
- 외부 서비스 장애 가능성
- 민감정보 및 개인정보의 외부 전송 여부
- LLM 응답의 정확성 및 신뢰성 검증

### Key Takeaways

- 외부 LLM API를 활용하면 모델을 직접 로딩하거나
  추론 연산을 수행할 필요가 없다.
- API Key는 환경변수를 활용하여 안전하게 관리한다.
- 외부 API 호출은 FastAPI 관점에서 I/O-bound 작업이다.
- AsyncOpenAI를 활용하여 비동기 API 호출을 구현할 수 있다.
- Pydantic을 활용하여 LLM 응답의 Schema를 정의할 수 있다.
- Structured Outputs는 응답의 구조를 보장하는 데 유용하지만
  내용의 정확성까지 보장하지는 않는다.
- Async Generator와 StreamingResponse를 활용하여
  비동기 Streaming을 구현할 수 있다.
- 작업의 특성에 따라 적절한 처리 방식을 선택해야 한다.

---

## 9. 종합 정리

### 9.1. 전체 학습 흐름

이번 FastAPI 학습에서는 기본적인 API 구현부터 Database 연동,
비동기 프로그래밍, AI 모델 Serving 및 Streaming까지 학습하였다.

단순히 API를 구현하는 것을 넘어 데이터 관리, 서버 자원의 효율적인 활용,
AI 모델의 서비스화까지 백엔드 시스템의 전반적인 구조를 이해하는 것이
주요 학습 목적이었다.

```mermaid
flowchart TD
    A[FastAPI 기본 및 CRUD]
    A --> B[Database 및 SQLAlchemy]
    B --> C[BackgroundTasks]
    C --> D[동기 및 비동기 프로그래밍]
    D --> E[FastAPI 비동기 전환]
    E --> F[LLM Serving]
    F --> G[Generator 및 Streaming]
    G --> H[OpenAI API 연동]
    H --> I[AI 기반 백엔드 서비스 구현]
```

### 9.2. 핵심 기술 및 역할

| 기술 | 핵심 역할 |
|---|---|
| FastAPI | API 구현 및 사용자 요청 처리 |
| Pydantic | 데이터 구조 정의 및 검증 |
| SQLAlchemy | Python 객체를 활용한 Database 관리 |
| Dependency Injection | 필요한 객체 및 자원의 제공과 관리 |
| Alembic | Database Schema 변경 이력 관리 |
| BackgroundTasks | API 응답과 후속 작업 분리 |
| async / await | I/O 대기 시간의 효율적인 활용 |
| Lifespan | 애플리케이션 시작 및 종료 시 자원 관리 |
| llama-cpp-python | 로컬 LLM 실행 및 추론 |
| Generator | 데이터의 순차적 생성 및 전달 |
| StreamingResponse | 생성되는 데이터를 순차적으로 전달 |
| AsyncOpenAI | 외부 LLM API의 비동기 호출 |

### 9.3. 문제와 해결 방법

각 기술을 단순히 사용하는 방법뿐만 아니라,
어떤 문제를 해결하기 위해 사용하는지 이해하는 것이 중요하다.

| 발생하는 문제 | 해결 방법 |
|---|---|
| 입력 데이터의 형식이 일관되지 않음 | Pydantic |
| 서버 종료 시 데이터가 유실됨 | Database |
| Python에서 SQL을 직접 관리하기 어려움 | ORM / SQLAlchemy |
| Database 구조 변경 관리가 어려움 | Alembic |
| 후속 작업으로 인해 API 응답이 지연됨 | BackgroundTasks |
| I/O 대기 시간이 비효율적으로 사용됨 | 비동기 프로그래밍 |
| 요청마다 모델을 로딩하는 것이 비효율적임 | Lifespan |
| 전체 LLM 응답 생성까지 기다려야 함 | Streaming |
| LLM을 직접 실행하기 위한 연산 자원이 부족함 | 외부 LLM API |

### 9.4. 반드시 구분해야 하는 핵심 개념

| 개념 | 핵심 차이 |
|---|---|
| 동기 vs. 비동기 | 작업 완료를 기다리는 방식의 차이 |
| Blocking vs. Non-blocking | 현재 실행 흐름의 차단 여부 |
| Concurrency vs. Parallelism | 여러 작업의 진행 시간 중첩 vs. 실제 동시 실행 |
| CPU-bound vs. I/O-bound | 연산 중심 vs. 입출력 대기 중심 |
| return vs. yield | 실행 종료 vs. 값 전달 및 실행 상태 유지 |
| yield vs. await | 값 전달 및 실행 중단 vs. 비동기 작업 완료 대기 |
| Non-streaming vs. Streaming | 전체 응답 전달 vs. 순차적 응답 전달 |
| Local LLM vs. External LLM API | 직접 모델 추론 vs. 외부 서버에 추론 요청 |

### 9.5. AI 기반 백엔드 시스템의 전체 구조

```mermaid
flowchart TD
    A[Client] <-->|Request / Response| B[FastAPI]

    B <--> C[Pydantic Validation]
    B <--> D[SQLAlchemy]
    D <--> E[(Database)]

    B <--> F[Local LLM]
    B <-->|Async API Call| G[External LLM API]

    F --> H[Generator]
    G --> I[Async Generator]

    H --> J[StreamingResponse]
    I --> J

    J -->|Streaming| A
```

FastAPI는 Client, Database, AI 모델 및 외부 서비스 사이에서
요청과 응답을 관리하는 역할을 수행한다.

각 구성 요소의 작업 특성에 따라 적절한 데이터 관리 방식,
동기 및 비동기 처리 방식, 응답 전달 방식을 선택해야 한다.

### 9.6. 향후 프로젝트 적용 방향

- FastAPI를 활용한 REST API 설계 및 구현
- Pydantic을 활용한 데이터 검증 및 구조화
- Database 연동 및 CRUD 구현
- I/O-bound 작업의 비동기 처리
- ML, DL 및 LLM 모델의 API 서비스화
- Streaming 기반 AI 서비스 구현
- 외부 AI API 연동 및 응답 데이터 활용

### 9.7. 남아 있는 문제와 다음 학습 방향

FastAPI를 활용하여 AI 모델의 추론 기능을 서비스로 제공할 수 있지만,
실제 서비스 운영을 위해서는 추가적으로 고려해야 할 문제가 존재한다.

- 개발 및 실행 환경의 일관성 확보
- API 서버와 AI 모델의 연산 자원 분리
- 다수의 AI 추론 요청 처리
- 작업 실패 및 재시도 관리
- 시스템 확장성 및 안정성 확보

특히 웹 서버의 동시성과 AI 모델 추론의 동시성은
서로 구분하여 고려해야 한다.

이러한 문제를 해결하기 위해 이후 Docker, Redis, Task Queue,
Worker 분리 및 시스템 아키텍처에 대해 학습한다.

※ 해당 내용은 별도의 Docker 학습 노트에서 정리한다.

---

### Final Takeaway

백엔드 개발은 단순히 API를 구현하는 것이 아니라,
데이터, 연산 자원, 요청, 응답 및 실행 흐름을 효율적으로
관리할 수 있는 시스템을 설계하는 과정이다.

각 기술의 사용 방법뿐만 아니라 해당 기술이 해결하려는 문제,
작업의 특성 및 기술적 한계를 이해하는 것이 중요하다.