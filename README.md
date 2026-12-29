# cue-web

> **음악 SNS 앱 [cue.](https://github.com/Rlatjddn12/cue)의 웹사이트.** 랜딩 페이지, 공유 링크(게시물·프로필·곡·초대) 미리보기, 개인정보처리방침·약관·아동 안전 정책, iOS Universal Link / Android App Link 파일.

- **만든 때:** 2026년 5월 22일 ~ 11월 (마지막 수정 12월)
- **스택:** 정적 HTML / CSS / JavaScript, Netlify 배포 (`netlify.toml`로 `/post/*`, `/profile/*`, `/track/*`, `/invite/*` 라우팅)
- **실행:** 빌드 없음. `npx serve .` 같은 정적 서버로 열거나 `index.html`을 브라우저로 열기. `main` 브랜치에 push하면 배포됨.

## 파일
| 파일 | 내용 |
|---|---|
| `index.html` | 랜딩 페이지 |
| `post.html`, `profile.html`, `track.html`, `invite.html` | 앱 공유 링크를 열었을 때 보이는 페이지 |
| `callback.html` | 로그인·인증 콜백 |
| `privacy.html`, `terms.html`, `child-safety.html` | 개인정보처리방침, 이용약관, 아동 안전 기준 (Google Play용) |
| `.well-known/` | `apple-app-site-association`, `assetlinks.json` |
