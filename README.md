# Official Doc Writer — 공문서 작성 도우미

`index.html`은 실제 공문서 초안 작성을 위한 단일 HTML 앱입니다. 가상 예시, 제목·수신·목적·요청·기한·붙임 입력, 텍스트 복사·TXT 저장·브라우저 인쇄를 지원합니다.

기존 기본 금융 대시보드 소스와 기능은 `finance-demo.html`에 보존했습니다. 투자·시장 데이터는 독립 확인이 필요하며 공식 기관의 투자 서비스가 아닙니다.

## 2026-12-28 · 사용자 중심 개선

공문서 작성 초안 페이지를 기본 화면으로 제공하고 문서 목적·수신·요청·기한·붙임을 구조화합니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 가상 교육장 협조 요청을 선택
2. 문서 제목과 수신 입력
3. TXT/PDF 저장
4. 결재 전 검토

### 검수할 항목
- [ ] 제목 누락
- [ ] 붙임 없음
- [ ] 긴 본문
- [ ] 인쇄 페이지 확인

### 사용 범위
문서 번호·결재·공식 기관 서식은 별도 확인. 기존 금융 화면은 별도 파일로 보존합니다.

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.

