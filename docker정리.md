# Docker를 활용한 웹 서비스 배포

**학습 목표:** Docker를 활용해 FastAPI 서비스를 컨테이너화하고, AI모델을 안정적으로 서빙할 수 있는 멀티 컨테이너 아키텍처를 구축

---

## 1. Docker 사용법

### 1.1 Docker개념
* **Docker:** 애플리케이션과 실행 환경을 하나로 묶어(컨테이너화) 어디서나 동일하게 실행할 수 있도록 격리된 환경을 제공하는 도구
* **필요성:** 개발자 PC와 운영 서버 간의 OS, 파이썬 버전, 라이브러리 차이로 발생하는 환경 불일치문제 해결
* **핵심 구성 요소**
    * **Image (이미지):** 실행환경(OS + 라이브러리 + 소스 코드)이 담긴 정적 설계도
    * **Container (컨테이너):** 이미지를 실제로 메모리에 올려 실행한 독립된 프로세스

### 1.2 Dockerfile 작성 및 주요 명령어
이미지를 빌드하기 위한 명세 스트립트

```dockerfile
FROM python:3.13-slim  
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

* `FROM`: 기반이 되는 베이스 이미지 지정
* `WORKDIR`: 컨테이너 내부의 작업 디렉토리 설정
* `COPY`: 로컬 파일/폴더를 컨테이너 내부로 복사
* `RUN`: 이미지 빌드 시 실행 할 명령어 (패키지 설치 등)
* `CMD`: 컨테이너가 시작 될 때 실행할 기본 명령어

---

## 2. FastAPI 서버 배포 및 Docker Compose

### 2.1 Docker Compose
API 서버(FastAPI), DB(MySQL), 캐시/메시지 브로커(Redis) 등 **여러 컨테이너를 하나의 서비스로 통합 관리**하기 위한 도구
* `docker-compose.yml` 파일로 전체 서비스 구조, 실행 순서(`depends_on`), 네트워크를 코드로 일괄 관리

### 2.2 FastAPI + MySQL 연동 구성
* **필수 패키지 (`requirements.txt`):** `sqlalchemy`, `pymysql`, `cryptography`
* **DB 연결 설정 (`connection.py`):** 컨테이너 간 통신 시 호스트명으로 서비스명(`db`) 사용
  ```python
  from sqlalchemy import create_engine
  from sqlalchemy.orm import sessionmaker

  DATABASE_URL = "mysql+pymysql://root:password@db:3306/app_db"
  engine = create_engine(DATABASE_URL)
  SessionFactory = sessionmaker(bind=engine, autocommit=False, autoflush=False, expire_on_commit=False)
  ```

### 2.3 데이터 영속성과 코드 동기화 (Volume)
`docker compose down` 실행 시 컨테이너가 삭제되면서 내부 DB 데이터도 함께 초기화됩니다. 이를 방지하고 개발 편의성을 높이기 위해 **Volume**을 사용합니다.

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - .:/app               # 로컬 코드 수정 사항을 컨테이너에 실시간 반영 (동기화)
    depends_on:
      - db

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: app_db
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql  # 컨테이너 삭제 후에도 DB 데이터 유지

volumes:
  db_data:
```

### 2.4 Docker Compose 주요 명령어
```bash
docker compose up -d          # 정의된 모든 컨테이너 백그라운드 실행
docker compose logs -f        # 실시간 통합 로그 확인
docker compose down           # 실행 중인 모든 컨테이너 중지 및 삭제
docker exec -it <컨테이너명> bash  # 실행 중인 컨테이너 내부 셸 접속
```

---

## 3. AI 모델 서빙 동시성 문제 해결

### 3.1 문제 원인 (Race Condition)
* LLM/Transformer 계열 모델은 추론 시 내부 상태(KV cache, attention buffer, context 등)를 유지하므로 기본적으로 **thread-safe하지 않음**
* 여러 요청이 동시에 단일 모델 인스턴스에 접근해 상태를 공유·수정하면 **Race Condition**이 발생하여 답변 문맥이 섞이거나 이전 요청이 이어지는 오류 발생

### 3.2 해결 아키텍처 (Queue & Worker 분리)
FastAPI 서버와 실제 추론을 담당하는 Worker를 분리하고, **Redis**를 중간 매개체로 배치합니다.

```text
[Client] ──▶ [FastAPI (api)] ──(enqueue)──▶ [Redis (Queue / Pub-Sub)] ──(dequeue)──▶ [Inference Worker]
```

1. **FastAPI (`api`):** 클라이언트 요청을 수신해 추론 작업(Task)을 Redis Queue에 적재(`enqueue`)
2. **Redis:** 비동기 메시지 브로커 역할 수행 (대기열 Queue 및 결과 전달용 Pub/Sub 지원)
3. **Inference Worker (`worker`):** Queue에서 작업을 하나씩 꺼내(`dequeue`) 모델을 독점 사용하여 추론 후, 결과를 Pub/Sub으로 FastAPI에 반환

### 3.3 주요 설정 및 확장
* **`.dockerignore` 활용:** 용량이 큰 AI 모델 파일(`models/`)은 이미지 빌드 시 제외하고 볼륨으로 마운트하여 이미지 경량화
* **컨테이너 구조 분리:** `api/`, `worker/`, `db`, `redis`를 `docker-compose.yml`로 통합 관리
* **Worker 스케일 아웃:** 트래픽 증가 시 독립된 모델 인스턴스를 가진 Worker 컨테이너 수를 늘려 동시 처리량 확장
  ```bash
  docker compose up --scale worker=2
  ```

  ---

### 동시성 해결
1. **요청 적재 및 비동기 대기 (`FastAPI` → `Redis Queue`)** 
    * FastAPI는 클라이언트 요청을 받아 추론 작업을 Redis Queue에 추가(`enqueue`)
    * 요청을 처리 중인 FastAPI의 코루틴은 추론 결과를 받을 때까지 `await`상태로 대기, 결과 수신용 채널을 구독(`listen`)
2. **독점 추론 (`Redis Queue` + `Inference Worker`)**
    * Worker는 Queue에서 작업을 하나씩 꺼내(`dequeue`) AI모델(`Llama` 등)을 독점 사용하여 추론 수행 (내부 상태 꼬임 원첨 차단)
3. **결과 반환 (`Worker` → `Redis Pub/Sub` → `FastAPI`)**
    * Queue(대기열)는 추론결과를 저장하는 용도로 사용X -> **Pub/Sub** 패턴 활용
    * 추론을 완료한 Worker(모델)가 열려 있는 채널로 결과를 발행(`puclish`)하면, `listen`상태로 `await` 중이던 FastAPI 코루틴이 결과를 수신해 클라이언트에게 최종 응답