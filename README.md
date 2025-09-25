# Nutri Fit PWA Wrapper

이 프로젝트는 Base44에서 호스팅 중인 앱을 PWA 셸로 감싸서 설치 가능하게 만든 최소 예제입니다.

- 원본 앱: https://nutri-fit-copy-7c7551d2.base44.app/
- 배포 대상: Netlify (또는 Vercel 등 정적 호스팅)

## 사용법
1) 이 폴더를 그대로 Netlify에 업로드(드래그&드롭)하거나, GitHub 연결 후 Import from Git으로 배포합니다.
2) 배포가 끝나면 브라우저에서 열어 "홈 화면에 추가"를 사용하면 설치형으로 동작합니다.
3) 오프라인에서는 셸(이 페이지)만 캐시되며, 외부 도메인(https://nutri-fit-copy-7c7551d2.base44.app/)의 컨텐츠는 인터넷 연결이 필요합니다.

## 주의
- 이 방식은 '런처'에 가깝습니다. 오프라인 사용·외부 자원 캐시는 제한됩니다(크로스 오리진).
- 완전한 PWA(오프라인 전체 동작)를 원하면, 원본 앱의 정적 파일을 자체 호스팅으로 옮기거나(Export/미러링) 직접 프레임워크(React/Next 등)로 재구현하세요.

## Analytics
- index.html의 GA4 스니펫에서 G-XXXXXXXXXX를 본인의 측정 ID로 교체하면 방문자/사용자 추적이 됩니다.
