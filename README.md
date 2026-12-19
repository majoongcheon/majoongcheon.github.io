# majoongcheon.github.io

조성기의 자기소개 페이지 소스입니다. 연구원(고체물리 박사 · 장비 운용)에서 MLOps 개발로 넘어오며 진행한 프로젝트와 경력을 한 페이지에 정리했습니다.

- 페이지: https://majoongcheon.github.io
- GitHub: https://github.com/majoongcheon

## 페이지에 있는 것

| 구역 | 내용 |
|---|---|
| 소개 | 연구 현장에서 개발로 넘어온 경위, 지금 듣는 MLOps 과정 |
| 경력 | 부트캠프 과정과 KAIST · IBS(RAON) · 고려대 연구 경력 |
| 프로젝트 | 코딩 · MLOps(부트캠프 미니프로젝트 · 공개 도구)와 연구 프로젝트. 카드를 누르면 설명이 펼쳐지고 저장소 · 서비스 · 발표 갤러리 링크가 있음 |
| 기술 · 자격 | 코딩 · MLOps / 연구 · 장비 / 자격 |
| 논문 · 특허 | SCI 논문 16편(주저자 3편), 등록 특허 1건, 학위논문 |
| 연락 | GitHub · 블로그 · 메일 |

### 프로젝트 목록 (코딩 · MLOps)

| 프로젝트 | 한 줄 소개 | 저장소 |
|---|---|---|
| combo-diagram | PlantUML 문법으로 쓴 그림을 PowerPoint 에서 고칠 수 있는 도형으로 만드는 MCP 서버 · CLI | [majoongcheon/combo-diagram](https://github.com/majoongcheon/combo-diagram) |
| 버스야 언제 올꺼니? | 대전 버스 도착 안내(BIS)의 오차를 예측해 보정하는 API, 매일 재학습 · 자동 배포 | [majoongcheon/D_bus_eta_aws](https://github.com/majoongcheon/D_bus_eta_aws) (비공개) |
| Klassic 재구성 | 국악보 변환 · 편집 서비스를 Docker Compose 컨테이너 환경으로 다시 구성(팀장) | [K-lassic/Klassic](https://github.com/K-lassic/Klassic) |
| Klassic 1차 | 오선보 · 정간보 인식과 국악기 연주 서빙 플랫폼 | [majoongcheon/project2610](https://github.com/majoongcheon/project2610) (비공개) |
| 곁, 돌봄의 무게를 읽다 | 발달장애인 보호자 돌봄부담 7문항 진단과 복지서비스 안내(팀장) | [majoongcheon/project2608](https://github.com/majoongcheon/project2608) |

자세한 설명은 페이지의 프로젝트 카드에 있습니다.

## 만든 방법

- Vite + React + TypeScript 한 페이지. 서버 · DB 없이 정적 파일로만 배포합니다.
- 내용은 `src/profile.ts` 한 곳에 모으고, `src/components/` 는 그 값을 읽어 그리기만 합니다. 내용을 바꿀 때는 `src/profile.ts` 만 고칩니다.
- 공개 페이지라 전화번호 · 주소 · 생년월일 같은 개인정보와 특정 기업 이름은 넣지 않습니다.
- 페이지 구성과 문구는 제가 정하고 고쳤으며, 코드와 이 README 는 Claude Code 에 지시해 작성했습니다.

## 로컬에서 보기

Node.js 22 기준입니다.

```bash
npm ci
npm run dev      # http://localhost:5173
npm run lint     # oxlint
npm run build    # tsc 검사 후 dist/ 생성
```

## 배포

`.github/workflows/deploy.yml` 이 GitHub Pages 로 배포합니다.

- PR: lint · build 만 실행해 깨지는지 확인합니다.
- main 에 병합(push): build 뒤 GitHub Pages 에 배포합니다.
- 사용자 사이트(`<아이디>.github.io`)라 Vite `base` 는 기본값 `/` 그대로입니다.

작업은 브랜치에서 하고 PR 로 main 에 합칩니다. 줄 끝 · 바이너리 판정은 `.gitattributes` 로 고정했습니다.
