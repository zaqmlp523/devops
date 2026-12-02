# 방명록 프로젝트: 방명록을 Argo CD로 배포하기까지

임재완 · 202344061

## 올린 파일

- `README.md`: 이 파일. 바꾼 설정, 실패담, 느낀 점
- `DevOps_프로젝트_발표_임재완_202344061.pptx`: 14주차 발표 자료 (발표자 노트에 대본)

## 결과

이번 프로젝트에서는 kubectl로 직접 배포하지 않고 PR로 배포했다.
파일을 고쳐 PR을 올리면 GitHub Actions가 검사하고, 머지하면 Argo CD가 알아서 클러스터에 반영한다.

| PR | 바꾼 것 |
|---|---|
| #19 | 제목을 "임재완 202344061 방명록"으로, 색을 보라색(#7c3aed)으로 (ConfigMap) |
| #20 | Pod 개수 2개 → 4개 |
| #21 | 접속 포트 30080 → 30090 |
| #22, #23 | readiness 경로를 `/wrong`으로 일부러 틀렸다가 `git revert`로 되돌림 |
| #24, #25 | 제목에 v2를 붙이는 코드 수정 → CI가 이미지 `f7fa68a` 빌드 → deployment.yaml 태그 변경 |

## 실패담

### 1. 클러스터를 다시 켰을 때의 결과

- 증상: minikube를 stop했다가 start했더니 redis는 1/1인데 방명록만 계속 0/1
- 확인: `describe`에 readiness 503, `logs`에 redis 이름을 못 찾아서 메모리 모드로 켜졌다고 나옴
- 원인: DNS가 준비되기 전에 앱이 먼저 떠서 redis를 못 찾음. liveness는 통과라 재시작도 안 됨
- 조치: `kubectl rollout restart` → Redis 연결 성공, 1/1

### 2. probe 경로를 일부러 틀렸을 때의 결과

- 증상: `/wrong`으로 바꿔 머지(#22). Argo CD는 Synced인데 Progressing, 새 Pod 2개가 0/1
- 확인: `logs`에 Redis 연결은 성공, `/wrong` 요청에 404만 계속 나옴
- 원인: 앱 문제가 아니라 probe 설정 오타. CI는 앱 코드만 봐서 그냥 통과
- 조치: `git revert`로 PR(#23). 그동안에도 옛 Pod가 남아 있어서 사이트는 안 죽었다

### 3. nano에 명령어를 붙여 넣었을 때의 결과

- 증상: 태그를 바꾼 커밋을 push했더니 Argo CD가 Sync Unknown에 에러 1개. 근데 Healthy였고 Pod도 그대로
- 확인: 에러에 deployment.yaml을 못 읽는다고 나옴. `git show HEAD`로 보니 파일 맨 위에 명령어 10줄이 들어가 있었다
- 원인: nano로 파일을 연 채 여러 줄을 붙여 넣었다. 입력을 nano가 받아서 뒤의 명령줄이 그대로 파일 내용이 됐다. CI는 YAML을 안 봐서 통과
- 조치: `git revert`로 되돌리고 진짜 태그 `f7fa68a`로 다시 PR(#25)

### 발표에선 뺀 것: ConfigMap을 바꿨는데 화면이 그대로

- 증상·원인: Argo CD는 Synced인데 화면은 옛 제목. 환경 변수는 Pod가 시작할 때만 읽기 때문
- 조치: `kubectl rollout restart`로 해결

## 느낀 점

- Compose랑 쿠버네티스는 달랐다. Compose는 내가 직접 띄우고 내렸는데, 쿠버네티스는 개수만 적어 두면 Pod가 죽어도 알아서 맞춰 줬다
- Git에 적힌 게 기준이다. kubectl로 Pod를 10개로 늘렸더니 Argo CD가 몇 초 만에 4개로 돌려놨다
- Running이어도 정상이 아닐 수 있다. 0/1이 두 번 나왔는데 원인이 달라서 결국 logs를 봐야 알았다
- CI 통과가 끝이 아니다. 깨진 YAML도 CI는 통과시켰고, 이번엔 Argo CD가 적용을 안 해서 살았다

## 다시 한다면

바꾸기 전 화면부터 찍어 두고, 막히면 그때그때 적어 두겠다.
명령어도 한 번에 붙여 넣지 않고 한 줄씩 결과를 보면서 치겠다.
