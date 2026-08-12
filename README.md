# 결브릿지 — 검증된 AI 앱 개발자 매칭 플랫폼

AI 부트캠프 6기 **7팀** 프로젝트입니다. AI 프로젝트를 처음 발주하는 스타트업 CTO가 **말이나 이력서가 아니라 과제 기반 결과로 실력이 검증된** AI 앱 개발자를 찾도록 돕습니다.

## 문제 정의

AI 프로젝트를 발주하려는 스타트업 CTO는 검증할 기준도, 판단해줄 내부 전문가도 없는 상태에서 개발자를 골라야 합니다. 포트폴리오와 면접만으로는 실제 구현 실력을 판단하기 어렵기 때문에, 잘못 뽑아 시간과 비용을 낭비할까 봐 결정을 내리지 못하고 프로젝트가 지연됩니다.

**핵심 가치** — 검증된 개발자를 빠르게 찾게 하고, 잘못된 채용으로 생기는 낭비를 줄여, AI 프로젝트를 안심하고 맡길 수 있게 합니다.

## MVP 범위

**1. 프로젝트 조건 입력과 인재 추천**
기업이 AI 기능 유형·기간·예산을 입력하면 조건에 맞는 검증 개발자 목록을 즉시 확인하고, 상위 후보 2~3명을 비교한 뒤 매칭을 신청합니다.

**2. 개발자 검증 프로필**
과제 기반 인증 배지와 실력 점수, 프로젝트 이력을 함께 보여줍니다. 이력서보다 검증 결과를 중심으로 판단하게 하는 것이 목적입니다.

**3. 성사 보증 안내**
중도 이탈 시 대체 개발자 보장 정책을 계약 전에 확인할 수 있게 하고, 진행 중 문제 발생 시 중재 요청 흐름으로 이어집니다.

## 기술 스택

React 18 · TypeScript · Vite · Tailwind CSS · Firebase · lucide-react · Docker (Node 22)

## 실행 방법

```bash
bun install
```

```bash
bun run dev
```

`.env.example`을 참고해 `.env`를 먼저 만들어야 합니다.

빌드 확인:

```bash
bun run build
```

커밋 전에는 `docs/pre-commit-checklist.md`를 확인합니다.

## 폴더 구조

```
src/
├── pages/
│   └── FreelancerRegisterPage.tsx   개발자 등록
├── components/
│   ├── ui/                          공통 UI
│   ├── FreelancerProfileForm.tsx    개발자 프로필 입력 폼
│   ├── FreelancerSidebar.tsx
│   └── FormField.tsx
├── services/
│   └── companySupport.ts            기업 지원 로직
└── lib/                             firebase · utils
```

Firestore 보안 규칙은 `firestore.rules`에 있습니다.

## 문서

| 문서 | 내용 |
| --- | --- |
| `AGENTS.md` | AI 작업 시 지켜야 할 실행 규칙 |
| `docs/prd-1.0.md` | 제품 요구사항 (문제 정의·핵심 가치·MVP 범위) |
| `docs/pre-commit-checklist.md` | 커밋 전 확인 목록 |
| `docs/project-rules.md` | 협업·브랜치·PR·병합 기준 |
| `docs/data-guide.md` | 데이터 이름·상태값·역할 기준 |
| `docs/design-system.md` | 화면 디자인 기준 |
| `docs/firebase-guide.md` | Firebase 사용 범위·환경변수·배포 |
| `docs/[매뉴얼] git-github-manual.md` | 팀 내부 Git·GitHub 사용 매뉴얼 |
| `docs/onboarding.md` | 클론 직후 팀 온보딩 절차 |

## 브랜치

기본 브랜치는 `main`이며, 총 13개 브랜치가 보존되어 있습니다. 개인 작업 브랜치(`student/*`, `hokyum`, `siyoung`), AI 작업 브랜치(`codex/*`), 핫픽스(`hotfix/*`)로 나뉩니다.

```bash
git branch -r
```

## 주의사항

- `.env`는 Git에 올리지 않습니다. Firebase 키는 `.env.example`에 이름만 공유합니다.
- 팀장이 PR 최종 병합을 담당합니다.

---

## 아카이브 안내

이 저장소는 AI 부트캠프 **6기 수료 자료를 보존하기 위한 아카이브**입니다.

- 원본 저장소 `AL06-Class/AL06TEAM07` 는 그대로 유지되며, 이 저장소는 사본입니다.
- 브랜치 13개와 전체 커밋 히스토리를 원본과 동일하게 보존했습니다. (README 커밋만 추가)
- **GitHub Actions는 비활성화**되어 있습니다.
- `.firebaserc` 가 원본 팀의 Firebase 프로젝트(`al06team7`)를 가리키고 있습니다. 운영 환경을 덮어쓰지 않도록 **배포하지 마세요.**
- 코드와 문서는 학습·참고용입니다. 로컬 실행은 가능하지만 운영 용도로 사용하지 않습니다.
