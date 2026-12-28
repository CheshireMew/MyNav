# MyNav - 간편하고 효율적인 개인 링크 모음

[中文](README.md) · **한국어**

<p align="center">
  <img src="image.png" alt="MyNav 첫 화면" width="600">
</p>

<p align="center">
  <a href="https://nav.blacknico.com/" target="_blank">🌐 온라인 데모</a>
</p>

> 사이트 정보 자동 수집, 카테고리 관리, 다크 모드를 지원하는 개인용 링크 모음입니다. 자주 찾는 사이트를 모아 나만의 시작 페이지를 만드세요.

## ✨ 특징

- 🚀 **메타데이터 자동 수집** - URL을 입력하면 사이트 제목, 설명, 아이콘을 가져옵니다.
- 📁 **카테고리 관리** - 여러 단계로 분류하고 드래그해 순서를 바꿀 수 있습니다.
- 🔍 **전체 검색** - 저장한 링크를 빠르게 찾습니다.
- 🌓 **다크 모드** - 시스템 테마에 맞춰 자동으로 전환합니다.
- 🔐 **보안** - JWT 인증과 bcrypt 비밀번호 해싱을 적용합니다.
- 📱 **반응형 디자인** - 데스크톱과 모바일에 맞춰 배치를 조절합니다.
- 🎨 **그라데이션 아이콘** - 아이콘을 불러오지 못하면 컬러 그라데이션 배경을 표시합니다.
- 🗂️ **데이터 가져오기·내보내기** - JSON 형식으로 일괄 처리합니다. 테스트 파일은 `test-bookmarks.json`입니다.
- 🔗 **맞춤 메뉴** - 상단에 바로가기 링크를 설정합니다.
- 🗺️ **검색 엔진 최적화(SEO)** - sitemap.xml을 자동 생성합니다.

---

## 📚 문서

- 🚀 [VPS 배포 가이드](docs/VPS_DEPLOYMENT.md) - 초기 설정부터 운영 환경 배포까지
- 🔐 [보안 기능 안내](#-보안-기능)
- 📦 [데이터 가져오기·내보내기](#브라우저-북마크-가져오기)

---

## 🛠️ 기술 스택

### 프런트엔드

- **React** - UI 프레임워크
- **Vite** - 빌드 도구
- Vanilla CSS

### 백엔드

- **Node.js** + **Express** - 서버 프레임워크
- **SQLite** - 경량 데이터베이스
- **JWT** - 사용자 인증
- **bcrypt** - 비밀번호 해싱
- **Cheerio** - 웹 페이지 메타데이터 수집

---

## 📦 빠른 시작

### 사전 요구 사항

- Node.js >= 24
- npm 또는 yarn

### 설치 순서

1. **프로젝트 복제**

```bash
git clone https://github.com/yourusername/mynav.git
cd mynav
```

2. **백엔드 의존성 설치**

```bash
cd server
npm install
```

3. **환경 변수 설정**

```bash
cd server
cp .env.example .env
```

**JWT 비밀 키는 반드시 바꾸세요.**

`.env` 파일을 열고 `JWT_SECRET` 값을 교체합니다.

```bash
# 방법 1. 온라인 도구로 생성
# https://randomkeygen.com/ 에서 "Fort Knox Passwords" 중 하나를 복사

# 방법 2. PowerShell로 생성(Windows)
-join ((48..57) + (65..90) + (97..122) | Get-Random -Count 32 | % {[char]$_})

# 방법 3. Linux/Mac에서 생성
openssl rand -base64 32
```

4. **백엔드 서비스 시작**

```bash
npm start
# 또는 PM2 사용
pm2 start src/index.js --name mynav-server
```

5. **프런트엔드 의존성 설치**

```bash
cd ../frontend
npm install
```

6. **프런트엔드 개발 서버 시작**

```bash
npm run dev
```

7. **브라우저 열기**

기본 로그인 주소 `http://localhost:5173/#login`으로 이동합니다.

기본 계정은 `admin` / `admin123`입니다.

---

## 🚀 운영 환경 배포

### 방법 1. 일반 배포

1. **프런트엔드 빌드**

```bash
cd frontend
npm run build
```

2. **Nginx 설정**

```nginx
server {
    listen 80;
    server_name your-domain.com;

    # 프런트엔드 정적 파일
    location / {
        root /path/to/mynav/frontend/dist;
        try_files $uri /index.html;
    }

    # 백엔드 API 프록시
    location /api {
        proxy_pass http://localhost:3001;
    }
    location /sitemap.xml {
        proxy_pass http://localhost:3001/sitemap.xml;
    }
    location /robots.txt {
        proxy_pass http://localhost:3001/robots.txt;
    }
}
```

3. **PM2로 백엔드 프로세스 관리**

```bash
pm2 start server/src/index.js --name mynav
pm2 save
pm2 startup
```

### 방법 2. Docker 배포

```bash
# 지원 예정
docker-compose up -d
```

---

## 📖 사용법

### 로그인

- 기본 로그인 경로인 `http://your-domain/#login`으로 이동합니다.
- 관리자 설정에서 로그인 경로를 바꿀 수 있습니다.

### 링크 추가

1. 사이드바에서 ‘➕ 링크 추가’를 클릭합니다.
2. URL을 입력하면 사이트 정보를 자동으로 가져옵니다.
3. 카테고리를 선택한 뒤 저장합니다.

### 카테고리 관리

- 사이드바에서 ‘📂 카테고리 관리’를 클릭합니다.
- 카테고리를 추가, 편집, 삭제할 수 있습니다.
- 하위 카테고리와 드래그 정렬을 지원합니다.

### 설정 변경

- 사이드바에서 ‘⚙️’를 클릭해 관리자 설정을 엽니다.
- 사용자 이름, 비밀번호, 로그인 경로를 변경할 수 있습니다.

### 브라우저 북마크 가져오기

**브라우저 북마크 파일 찾기** (숨김 파일)

**Windows**

- Chrome: `%LOCALAPPDATA%\Google\Chrome\User Data\Default\Bookmarks`
- Edge: `%LOCALAPPDATA%\Microsoft\Edge\User Data\Default\Bookmarks`

**macOS**

- Chrome: `~/Library/Application Support/Google/Chrome/Default/Bookmarks`
- Edge: `~/Library/Application Support/Microsoft Edge/Default/Bookmarks`

**Linux**

- Chrome: `~/.config/google-chrome/Default/Bookmarks`

북마크 파일을 프로젝트 디렉터리에 복사한 뒤 ‘데이터 가져오기·내보내기’에서 불러옵니다.

> 💡 **팁** 프로젝트에 포함된 `test-bookmarks.json`을 예시로 사용할 수도 있습니다.

---

## 🔒 보안 기능

- JWT 토큰 인증(24시간 유효)
- ✅ bcrypt 비밀번호 해싱(평문 비밀번호 자동 마이그레이션)
- ✅ 로그인 시도 횟수 제한(15분에 최대 5회)
- ✅ 로그인 진입점 숨기기(사용자 지정 해시 경로)
- ⚠️ 배포 시 HTTPS를 설정하세요.

---

## 📁 프로젝트 구조

```
MyNav/
├── server/              # 백엔드
│   ├── src/
│   │   ├── index.js    # 기본 진입점
│   │   ├── db.js       # 데이터베이스 초기화
│   │   └── scraper.js  # 메타데이터 수집
│   ├── .env.example
│   └── package.json
├── frontend/            # 프런트엔드
│   ├── src/
│   │   ├── App.jsx     # 기본 컴포넌트
│   │   └── index.css   # 스타일
│   └── package.json
└── README.md
```

---

## 🤝 기여

이슈와 풀 리퀘스트를 환영합니다!

---

## 📄 라이선스

[MIT](LICENSE)

---

## 🙏 감사의 말

여러 링크 모음 사이트 프로젝트에서 영감을 얻었습니다. 오픈 소스 커뮤니티에 감사드립니다!

---

**⭐ 이 프로젝트가 도움이 되었다면 스타를 눌러 주세요!**
