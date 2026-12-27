# Inchichi Studio 공식 GitHub Pages 사이트 (`https://inchiyeon.github.io`)

모아퐁(Moapong) Google Play 출시에 필요한 **개인정보처리방침 · 이용약관 · `app-ads.txt` · 문의 페이지** 세트입니다.

## 포함된 파일
- `index.html` — 스튜디오 & 모아퐁 공식 홈 (한/영 자동 감지 + 전환 버튼)
- `moapong/privacy.html` — 한/영 개인정보처리방침
- `moapong/terms.html` — 한/영 이용약관 (7일 청약철회/환불 안내 포함)
- `app-ads.txt` — 광고 인증 파일 *(LevelPlay 대시보드 실제 라인 붙여넣기 필요)*
- `assets/moapong_icon.png` — 모아퐁 앱 아이콘

## 1분 만에 사이트 켜기
1. GitHub(`inchiyeon`)에서 **`+` → New repository** 클릭
2. **Repository name**: `inchiyeon.github.io` (반드시 정확히 일치)
3. **Public** 선택 → **Create repository** 클릭
4. 방법 A (터미널 권장):
   ```powershell
   cd C:\Users\ms990\Projects\inchiyeon.github.io
   git remote add origin https://github.com/inchiyeon/inchiyeon.github.io.git
   git push -u origin main
   ```
   방법 B (웹 업로드): 저장소 화면에서 **uploading an existing file** 클릭 후 이 폴더 안 파일/폴더를 드래그 앤 드롭 → **Commit changes**

## Google Play Console에 입력할 주소
- **개발자 웹사이트**: `https://inchiyeon.github.io`
- **개인정보처리방침 URL**: `https://inchiyeon.github.io/moapong/privacy.html`
- **이용약관 URL**: `https://inchiyeon.github.io/moapong/terms.html`
- **문의 이메일**: `inchichi.studio@gmail.com`

## 마지막 체크 (`app-ads.txt`)
LevelPlay 대시보드(`https://platform.ironsrc.com/` → Account → `app-ads.txt`)의 실제 라인을 `app-ads.txt`에 붙여넣고 다시 push(또는 웹 수정 커밋)하면 완료됩니다.
