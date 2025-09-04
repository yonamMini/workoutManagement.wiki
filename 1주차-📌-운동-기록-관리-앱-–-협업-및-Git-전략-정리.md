Welcome to the workoutManagement wiki!
📌 운동 기록 관리 앱 – 협업 및 Git 전략 정리
👥 역할 분배 (4명)

백엔드 개발자 A

Spring Boot 프로젝트 세팅, 회원가입/로그인(JWT)

운동 기록 CRUD API

백엔드 개발자 B

MySQL DB 스키마 설계

Repository/Service 구현

통계 로직 (주간/월간 운동량, 칼로리 등)

프론트엔드 개발자 C

React 프로젝트 세팅

UI (운동 기록 입력, 리스트, 상세 페이지)

Axios로 API 연동

프론트엔드 개발자 D

디자인/UX (Material UI, Tailwind 등)

통계 페이지 차트(Chart.js, Recharts)

반응형 UI

🌱 Git 브랜치 전략

main: 항상 안정적인 버전 (배포용)

develop: 팀 개발 통합 브랜치 (main에 병합 전 테스트용)

feature/: 개인 작업 브랜치 (예: feature/backend-auth, feature/frontend-chart)

(선택) hotfix/: 긴급 수정

🔗 Git 협업 흐름

팀장이 GitHub에 원격 저장소 생성 → 팀원들이 clone

git clone https://github.com/팀이름/운동기록앱.git


로컬에서 브랜치 생성

git checkout -b feature/backend-auth


원격(GitHub)에 같은 이름의 브랜치 생성 & 연결

git push -u origin feature/backend-auth


작업 후 커밋 & 원격 브랜치에 push

git add .
git commit -m "회원가입 API 구현"
git push origin feature/backend-auth


GitHub에서 Pull Request(PR) 생성 → 리뷰 후 develop에 merge

일정 단위로 develop → main에 merge (배포)

✅ 핵심 정리

main에 직접 push ❌

각자 로컬에서 feature 브랜치 생성 → GitHub 원격 브랜치에 연결 → 작업 내용 push ⭕

최종 병합은 PR을 통해 리뷰 후 develop → main 순서로 진행