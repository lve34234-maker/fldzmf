# 링클 (Linkle)

링크 & 파일 저장소 플랫폼

## 기능

- 🔗 링크/파일 공개·비공개·팀 공유
- 👥 팀 생성, 채팅, 가입 신청
- 🎨 캔바(Canva) 게시물 인라인 뷰어
- 🌐 다국어 지원 (한국어/English/日本語/中文)
- 💬 채팅 메시지 자동 번역
- 🏅 배지 시스템 (회사, 사업자, 크리에이터, 공식 등)
- 🖼 배경화면 커스터마이징
- 🌙 라이트/다크 모드

## 배포

### Vercel (권장)

1. [GitHub](https://github.com)에 이 레포지토리를 push
2. [Vercel](https://vercel.com)에 로그인 → **Add New Project**
3. GitHub 레포 선택 → **Deploy**
4. 별도 빌드 설정 불필요 — `vercel.json`이 자동 처리

```bash
# 로컬 개발 서버
npm run dev
```

### 수동 Vercel CLI 배포

```bash
npm i -g vercel
vercel --prod
```

## 기술 스택

- 순수 HTML / CSS / Vanilla JS (빌드 도구 없음)
- 데이터 저장: `localStorage` (브라우저 내)
- 배포: Vercel (정적 파일 서빙)

## 주의사항

- 모든 데이터는 **브라우저 localStorage**에 저장됩니다.
- 브라우저 캐시/데이터를 삭제하면 데이터가 초기화됩니다.
- 최초 실행 시 관리자 계정을 직접 생성해야 합니다.
