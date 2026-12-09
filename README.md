# 용사의 대륙 (Firebase + GitHub + Render)

## 1. Firebase
1. console.firebase.google.com → 프로젝트 만들기 → 웹 앱 추가 → 나오는 설정값을 `index.html` 아래쪽의 `const FB={...}`에 붙여넣기
2. Authentication → 로그인 방법 → **이메일/비밀번호** 사용 설정
3. Realtime Database → 데이터베이스 만들기 → **규칙** 탭에 `database.rules.json` 내용 붙여넣고 게시
4. 게임에서 본인 계정으로 회원가입 → Authentication > 사용자 탭에서 내 **UID 복사**
5. Realtime Database 데이터 탭에서 `admins` → 그 아래 `내UID` = `true` 추가 (이 계정만 관리자 버튼이 보입니다)

## 2. GitHub
`git init && git add . && git commit -m "rpg" && git remote add origin <레포주소> && git push -u origin main`

## 3. Render
New → **Static Site** → GitHub 레포 연결 → Build Command 비우기, Publish Directory `.` → Create
배포 주소가 나오면 Firebase → Authentication → 설정 → **승인된 도메인**에 그 주소 추가

## 주의
클라이언트를 믿는 방식이라 개발자 도구로 조작하는 유저는 막을 수 없습니다. 진짜 보안이 필요하면 서버 검증이 필요합니다.
