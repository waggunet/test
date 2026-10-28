# test

`create-next-app`으로 만든 Next.js 테스트용 저장소입니다. 별도 기능은 없습니다.

## 구성

- Next.js 16.2.2, React 19.2.4, TypeScript, Tailwind CSS 4, ESLint 9
- `app/` : `create-next-app`의 기본 레이아웃(`layout.tsx`)과 시작 페이지(`page.tsx`)
- `src/app/page.tsx` : 화면 가운데에 "Hello World"를 표시하는 페이지
- `AGENTS.md`, `CLAUDE.md` : AI 코딩 에이전트용 안내 파일

> 참고: 루트 `app/`과 `src/app/`이 함께 있습니다. Next.js는 보통 루트 `app/`을 우선하기 때문에, "Hello World" 대신 기본 시작 페이지가 나올 수 있습니다. 둘 중 하나만 남기는 것을 권장합니다.

## 실행

```bash
npm install
npm run dev      # 개발 서버 (build / start / lint 스크립트도 있음)
```

필요한 환경 변수는 없습니다.
