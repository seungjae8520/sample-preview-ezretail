# EzNet 프리뷰 페이지

개발 전 동업자 검토용 프리뷰 페이지입니다.

## 📁 파일 구조

```
preview/
├── sitemap.html              # 사이트맵 (시작 페이지)
├── common.css                # 공통 스타일시트
├── index.html                # 1. 랜딩 페이지
├── signup.html               # 2. 회원가입
├── signup-complete.html      # 3. 회원가입 완료
├── login.html                # 4. 로그인
├── order.html                # 5. 상품 구매
├── my-orders.html            # 6. 내 구매현황
├── dealer-apply.html         # 7. 대리점 신청
├── dealer-pending.html       # 8. 대리점 신청 대기
├── dealer-dashboard.html     # 9. 대리점 대시보드
├── admin-login.html          # 10. 관리자 로그인
├── admin-home.html           # 11. 관리자 홈
├── admin-dealers.html        # 12. 대리점 관리
├── admin-dealer-applications.html  # 13. 대리점 신청 관리
└── README.md                 # 이 파일
```

## 🚀 사용 방법

### 로컬에서 확인
1. `sitemap.html` 파일을 브라우저로 열기
2. 각 페이지 카드를 클릭하여 페이지 이동

### GitHub Pages로 배포
1. 이 폴더를 GitHub 저장소에 푸시
2. GitHub Pages 설정에서 `/preview` 폴더를 소스로 선택
3. 배포된 URL의 `/sitemap.html`로 접속

예시: `https://username.github.io/Eznet/preview/sitemap.html`

## ⚠️ 주의사항

- 이 페이지들은 **레이아웃 프리뷰**입니다
- 실제 기능(로그인, 결제 등)은 작동하지 않습니다
- 버튼 클릭 시 실제 페이지 이동만 가능합니다
- 모든 링크는 상대 경로(`./`)를 사용하여 GitHub Pages 호환

## 📱 반응형 디자인

- 모바일 기기에서도 정상 작동
- 768px 이하에서 모바일 레이아웃 적용
- 한글 텍스트 최적화 (단어 단위 줄바꿈)

## 🎨 디자인 컨셉

- **색상**: 보라색 계열 (Primary: #4f46e5)
- **스타일**: 심플하고 모던한 디자인
- **폰트**: 시스템 기본 폰트 사용
- **컴포넌트**: 카드, 버튼, 폼, 테이블, 뱃지 등

## 📄 관련 문서

- [제작용 기획서 (3차 심플버전 완전판)](../제작용%20기획서%20(3차%20심플버전%20완전판).md)
- [3차 심플버전 시각화](../3차_심플버전_시각화.html)

## 👥 문의

프리뷰 페이지에 대한 피드백이나 수정 요청사항이 있으시면 말씀해주세요.
