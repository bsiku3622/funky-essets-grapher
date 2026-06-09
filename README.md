# Grapher

노드와 엣지로 구성된 그래프·다이어그램을 브라우저에서 그리고 PNG로 내보냅니다. 알고리즘 설명·자료구조 시각화·발표 슬라이드용 다이어그램에 씁니다.

## 기능

- 노드 추가·이동·삭제 · 엣지 연결
- 8가지 노드 색상 (funky neon 팔레트, White 포함)
- 팬·줌으로 작업 영역 탐색
- 크림 배경의 PNG 내보내기
- 마지막 상태 `localStorage`에 자동 저장

## 시작하기

```bash
npm install
npm run dev
```

`http://localhost:5173`에서 열립니다.

## 스크립트

| 명령 | 설명 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 타입 체크 후 프로덕션 빌드 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run lint` | ESLint 검사 |

## 기술 스택

React 19 · TypeScript · Vite · [`@studio-baeks/funky-ui`](https://www.npmjs.com/package/@studio-baeks/funky-ui) · Canvas API

## 배포 (Vercel)

저장소를 Vercel에 연결하면 `vercel.json` 설정대로 자동 배포됩니다. CLI로 배포하려면:

```bash
npm i -g vercel
vercel        # 프리뷰
vercel --prod # 프로덕션
```

## 라이선스

[MIT](./LICENSE)
