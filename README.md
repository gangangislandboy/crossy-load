# bababoy road (Open World)

단일 HTML 기반 크로시로드 스타일 게임. `dist/` 폴더가 배포 대상입니다.

## 배포 (Cloudflare Pages + GitHub 자동 배포)

### 방법 1 (권장, 비개발자용): Cloudflare Pages "Git 연결"
1. GitHub에서 새 빈 저장소를 만듭니다 (예: `crossy-road`).
2. 이 폴더를 해당 저장소에 push 합니다:
   ```
   git remote add origin https://github.com/<USER>/crossy-road.git
   git branch -M main
   git push -u origin main
   ```
3. Cloudflare 대시보드 → Pages → Create a project → Connect to Git → 저장소 선택.
4. 빌드 설정: Build command = (비워두기), Build output directory = `dist`.
5. Save and Deploy. 이후 `git push` 할 때마다 자동 배포됩니다.

### 방법 2 (고급): GitHub Actions 직접 배포
저장소 Settings → Secrets and variables → Actions 에 아래 시크릿 추가:
- `CLOUDFLARE_API_TOKEN` (Cloudflare API 토큰, Pages Edit 권한)
- `CLOUDFLARE_ACCOUNT_ID` (Cloudflare 계정 ID)

`main` 브랜치 push 시 `.github/workflows/deploy.yml`이 자동 실행됩니다.

### 로컬 직접 배포 (wrangler)
```
cd /tmp/deploy-tools && npx wrangler pages deploy /home/stu5040/dist --project-name=crossy-road
```
(최초 1회 `npx wrangler login` 필요)

## 파일
- `crossy-road.html` : 소스 (단일 HTML)
- `dist/` : 배포용 (index.html + three.min.js + peerjs.min.js)
- `three.min.js`, `peerjs.min.js` : 로컬 라이브러리
