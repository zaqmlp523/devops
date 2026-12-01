# 프로젝트: 방명록 GitOps 파이프라인 완주

임재완 · 202344061 · 발표 자료: 같은 폴더의 pptx 파일

## 결과

코드·설정 수정 → PR → GitHub Actions(검사·이미지 빌드) → 머지 → Argo CD 자동 동기화 → 롤링 업데이트.
kubectl로 직접 배포하지 않고 PR로만 바꿨다.

| PR | 바꾼 것 |
|---|---|
| #19 | APP_TITLE "임재완 202344061 방명록", THEME_COLOR #7c3aed (ConfigMap) |
| #20 | replicas 2 → 4 |
| #21 | nodePort 30080 → 30090 |
| #22 · #23 | readiness 경로 `/wrong`으로 고장 → `git revert`로 원복 |
| #24 · #25 | 제목에 v2 표시(코드 수정) → CI 이미지 `f7fa68a` → deployment.yaml 태그 변경 |

## 실패담

1. **재부팅 후 0/1**
   - 증상·확인: `describe`에서 503, `logs`에서 Redis 이름 해석 실패.
   - 원인·조치: DNS가 준비되기 전에 앱이 떠서 생긴 문제. `rollout restart`로 해결.
2. **probe 경로 오타 (일부러)**
   - 증상·확인: Synced인데 Progressing, `logs`에 `GET /wrong 404`.
   - 결과·조치: 롤링 업데이트가 옛 Pod를 남겨서 서비스는 유지됨. `git revert` PR로 원복.
3. **이미지 태그 배포 중 YAML 깨짐**
   - 증상·확인: 명령 묶음을 붙여 넣다가 nano에 명령어 10줄이 들어간 채 push됨. Argo CD가 Sync Unknown, ComparisonError.
   - 결과·조치: 반영을 멈추고 기존 상태를 유지함. `git revert` 후 진짜 태그로 PR.
4. (부록) **ConfigMap을 바꿨는데 Synced인데 화면이 그대로**
   - 원인·조치: 환경 변수는 Pod 시작 때만 읽는다. `rollout restart`로 해결.

## 느낀 점 / 다시 한다면

- Git이 곧 진실이다. `kubectl scale`로 10개로 늘린 것을 Argo CD가 4개로 되돌렸다.
- 같은 0/1도 원인은 logs가 가른다. CI 통과가 배포 가능하다는 뜻은 아니다.
- 다시 한다면 바꾸기 전 상태부터 캡처하고, 막히는 순간 바로 기록하겠다. 명령은 한 줄씩 결과를 보며 치겠다.
