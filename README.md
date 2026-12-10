## 목표
- 화면 http://localhost:5173 에서 dev 계정(admin-t1 / vendor-v1 / inspector-v1, 비밀번호 공통 Dh-Local#2026)으로 로그인할 수 있게 한다
- DB는 Docker의 Postgres(back/compose.yaml의 db 서비스)를 쓴다. 데모 데이터는 백엔드를 dev 프로파일로 처음 띄울 때 Flyway가 db/dev의 시드 SQL로 자동으로 넣는다

## 진행 순서
1. 사전 확인: Docker Desktop이 실행 중인지, JDK(다른 PC에서는 Java 25로 기동 확인)와 Node/npm이 있는지 본다. 없는 게 있으면 설치하지 말고 나에게 알려줘
2. `docker compose -f back/compose.yaml up -d db mailhog`
   - minio는 다른 PC에서 `minio/minio` 이미지 pull이 거부(pull access denied)돼 빼고 띄웠다. 여기서도 시도해 보고, 안 되면 db·mailhog만 띄운다
   - db 상태가 healthy가 될 때까지 기다린 뒤 다음으로 넘어간다
3. 5432 포트 충돌 확인: Windows에 Postgres가 직접 설치돼 있으면 그쪽이 localhost:5432를 먼저 잡아서, 백엔드가 Docker DB 대신 그쪽에 붙는다. 그러면 "dh" 사용자 인증 실패로 Flyway에서 멈춘다
   - `Get-NetTCPConnection -LocalPort 5432 -State Listen`으로 포트를 잡은 프로세스를 확인한다
   - 충돌하면 Windows Postgres 서비스는 멈추지 말고(내가 판단할 일) 중계 컨테이너로 우회한다
     `docker run -d --name dh-pgfwd --restart unless-stopped --network dh-inspection_default -p 15432:5432 alpine/socat tcp-listen:5432,fork,reuseaddr tcp-connect:db:5432`
     이때 백엔드에 `--spring.datasource.url=jdbc:postgresql://localhost:15432/dh_inspection`를 추가한다
4. 프런트 의존성: `front/node_modules`가 없으면 front에서 `npm ci`
5. 백엔드 기동(백그라운드):
   `cd back; .\gradlew.bat bootRun "-Pfront.skip" --args="--spring.profiles.active=dev"`
   (3번에서 우회했다면 --args 안에 datasource.url도 넣는다)
   - `--spring.profiles.active=dev`는 필수다. 없으면 계정도 데모 데이터도 들어가지 않는다
   - `"-Pfront.skip"`도 필수이고 PowerShell에서는 반드시 따옴표로 감싼다. 없으면 bootRun이 front에서 npm ci를 돌려서 실행 중인 Vite와 충돌하고 node_modules가 깨진다
6. 프런트 기동(백그라운드): front에서 `npm run dev`
7. 확인 후 보고:
   - http://localhost:8080/actuator/health 가 UP
   - http://localhost:5173 이 200
   - admin-t1으로 POST /api/auth/login 이 200

## 데이터 유지에 관해 지켜줄 것
- DB는 Docker 볼륨 `dh-inspection_pgdata`에 저장된다. 이 볼륨만 남아 있으면 재기동·재부팅 후에도 데이터가 유지된다
- `docker compose down -v`, `docker volume rm`, Docker 데이터 정리(Clean/Purge)·초기화는 절대 하지 않는다
- 이미 적용된 Flyway SQL(back/src/main/resources/db/**)은 고치지 않는다. 고치면 체크섬 오류로 서버가 뜨지 않는다
- 파일 수정·커밋·push는 하지 않는다. 띄우기만 한다

## 마지막으로 할 것
- 실제로 쓴 기동 절차(5432 충돌 여부, 중계 컨테이너 사용 여부, 실제로 쓴 명령어)를 너의 메모리에 저장해 둬
  다음에 내가 "서버 띄워줘"라고만 해도, 볼륨은 그대로 두고 꺼진 것만 다시 켜는 방식으로 같은 절차를 재현할 수 있게
- 지금 떠 있는 백엔드·프런트는 세션이 끝나면 같이 꺼질 수 있다는 것과, 그래도 DB 데이터는 남는다는 것을 나에게 알려줘
