# STRUCTURE — beautyforme-sample (포미뷰티 Beauty For Me)

> 배포 주소(예정): https://beautyforme-sample.lgt3232.workers.dev/ · 레포 Daorl8/beautyforme-sample(**비공개 · 이름 그대로**) · v0.2.0

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인) · 「Satin Review」(v0.2.0) | ✅ |
| bf-neck.webp | 소개 사진 730×810(589034875 포스터 배경 크롭) | ✅ |
| bf-skin.webp | 전문 관리 사진 480×600(588647758 포스터 배경 크롭) | ✅ |
| bf-pretendard.woff2 | Pretendard 300–700 서브셋 | ✅ |
| bf-cinzel.woff2 | Cinzel 400–600 ASCII · ©(워드마크 · 섹션 영문 · 숫자) | ✅ |
| bf-dmsans.woff2 | DM Sans opsz 14 · 400–600 ASCII · © | ✅ |
| og-bf.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-bf.png | 아이콘 180×180(먹 + FM Cinzel) | ✅ |
| wrangler.toml | name = beautyforme-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky 종이 · FOR ME + 포미뷰티 · 메뉴 4 · 네이버 예약 / 900 미만 + 섹션 링크 줄) → 히어로 #top(PC 7:5 = 크림 글자 판 「아름다운 나를위한 공간 'Beauty For Me'」 · FOR ME · 포미뷰티 · 광주 트러블관리 / 윤곽관리 / 등관리 전문 에스테틱, 포미뷰티입니다 · 강요없는 1:1 퍼스널 피부관리 전문 · 네이버 예약 · 카카오톡 문의 · 전화 | 새틴 판(BEAUTY FOR ME · 선 사이 '나를 위한 아름다움') / 모바일 글자 판 아래 새틴 판) → #about(종이 · 목선 사진 | Consultation · 소개 2문장 · 40분 상담 인용 · 3단계) → #care(크림 · Three Cares 1–3 + 웨딩 안내 | 쇄골 사진) → #price(종이 · Care Menu · 첫방문 + 4묶음 2열 · 회원가 · 상담 안내) → 맺음 띠(새틴 · BEAUTY FOR ME · 꾸준한 변화과정 · 풍암동 포미뷰티입니다^^) → #visit(크림 · 주소 · 도보 · 버스 · 전화 · 네이버 예약 · 카톡 · 톡톡 | 주소 지도) → 푸터(먹) → 모바일 하단 바(네이버 예약 · 카카오톡 · 전화)

## 토큰 (v0.2.0)
바탕 #EDEDED · 종이 #F7F7F7 · 선 #DADADA · #B9B9B9 · 먹 #4A423D(글자 · 메인 버튼) · 본문 #4F4945 · 회색 #68645F · 새틴 = 방사 그라데이션 #F9F9F9 → #DCDCDC + 사선 하이라이트 · 푸터 #3B3430 · 푸터 글자 #E0DCD8 · #B9B2AC · 모서리 2px · --head PC 73 / 모바일 103 / 가로 폰 61
