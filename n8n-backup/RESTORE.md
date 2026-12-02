# n8n 복원 가이드 (2026-12-02 포맷 대비 백업)

## 백업 구성

| 파일 | git | 내용 |
|---|---|---|
| `n8n_data_20261202.tar.gz` | ❌ 제외 (외부 보관 필수) | Docker 볼륨 `n8n_data` 전체. 워크플로우 10, credential 2, 실행기록, 암호화 키(`config`) 포함. **이것만 있으면 완전 복원** |
| `creds.json` | ❌ 제외 (외부 보관 필수) | credential 평문 export (Gemini API, Google Service Account) |
| `goesenKCWrYBDBSG.json` | ❌ 제외 (외부 보관 필수) | YouTube Scout 워크플로우 (YouTube Data API 키 하드코딩) |
| 나머지 `*.json` 9개 | ✅ GitHub | 워크플로우 export (키 없음) |

백업 당시 환경: n8n `2.19.5`, 컨테이너명 `n8n`, 포트 `5678`, ngrok 고정 도메인 `gleaming-uneaten-handstand.ngrok-free.dev`

---

## 방법 A — 볼륨 통째로 복원 (권장)

1. Docker Desktop 설치 후 실행
2. `n8n_data_20261202.tar.gz`를 이 `n8n-backup/` 폴더에 넣고, 이 폴더에서 PowerShell 실행:

```powershell
docker volume create n8n_data
docker run --rm -v n8n_data:/data -v "${PWD}:/backup" alpine sh -c "cd /data && tar xzf /backup/n8n_data_20261202.tar.gz && chown -R 1000:1000 /data"
```

3. n8n 실행 (백업 당시와 같은 버전·설정):

```powershell
docker run -d --name n8n -p 5678:5678 `
  -v n8n_data:/home/node/.n8n `
  -e N8N_HOST=gleaming-uneaten-handstand.ngrok-free.dev `
  -e N8N_PROTOCOL=https `
  -e WEBHOOK_URL=https://gleaming-uneaten-handstand.ngrok-free.dev/ `
  docker.n8n.io/n8nio/n8n:2.19.5
```

4. http://localhost:5678 접속 → 기존 계정으로 로그인 → 워크플로우·credential 그대로 있는지 확인
5. `motionx-gtm` 등 필요한 워크플로우가 **Active** 상태인지 확인

## 방법 B — JSON으로 복원 (tar가 없을 때)

1. 위 3번 명령으로 빈 n8n 실행 → 계정 새로 생성
2. 이 폴더에서:

```powershell
docker cp . n8n:/home/node/restore
docker exec n8n n8n import:credentials --input=/home/node/restore/creds.json
docker exec n8n n8n import:workflow --separate --input=/home/node/restore/
```

3. UI에서 각 워크플로우의 credential 연결 확인 후 Active 켜기

> `--separate`는 폴더 안 모든 `.json`을 워크플로우로 읽으므로 `creds.json`이 섞여 에러가 나면 creds.json을 잠시 다른 폴더로 옮긴 뒤 실행.

---

## ngrok

1. ngrok 설치 → https://dashboard.ngrok.com 에서 authtoken 복사
2. `ngrok config add-authtoken <토큰>`
3. `ngrok http --url=gleaming-uneaten-handstand.ngrok-free.dev 5678`

도메인이 바뀌면 n8n의 `N8N_HOST`/`WEBHOOK_URL`과 사이트의 `VITE_N8N_URL`(`src/components/calculator/types.ts` fallback 포함)을 같이 바꿔야 함.

## 할 일 (나중에)

- YouTube Scout의 하드코딩 키를 n8n credential(Query Auth, 파라미터 `key`)로 옮기고 다시 export
- Google Cloud 콘솔에서 해당 키를 YouTube Data API v3 전용으로 제한
