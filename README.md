주요 기능
1. 메인 다크 우드 책장
   -상단 및 하단 책장: 상단과 하단에 꽂힌 책 등을 클릭하면 책이 펼쳐지는 모달 창과 함께 해당 도서의 명대사를 감상할 수 있습니다.
   -포스트잇 방명록: local storage를 활용하여 방문자가 직접 포스트잇에 짧은 글을 남기고 저장할 수 있으며 포스트잇이 모두 채워지면 새 포스트잇이 자동으로 추가됩니다. 또한, 우클릭으로 개별 삭제도 가능합니다.
   -장르별 서재 이동: 좌, 우 책장 아이콘을 통해 6개의 특화된 장르별 페이지로 이동합니다.
2. 장르별 맞춤형 테마 배경
   -단일 CSS파일을 공유하면서도, 각 HTML문서의 <body> 태그에 부여된 테마 클래스에 따라 완전히 다른 시각적 분위기와 CSS애니메이션을 제공합니다.
 
  - 서양 고전소설: classical_literature.htmltheme-classic(벽난로 아치와 타오르는 장작불, 좌우 고전 책장 실루엣, 따뜻한 마호가니·호박빛 조명)
  - 청소년 문학: ya_fiction.htmltheme-ya(해 질 녘 노을빛 하늘, 코랄·골드 그라데이션과 황혼의 산 능선 실루엣)
  - 한국문학: korean_literature.htmltheme-korean(한옥 기와 처마, 좌우 창호지 격자 문살, 은은한 보름달과 수묵 산수화 능선)
  - 동화: fairy_tale.htmltheme-fairy(파스텔 밤하늘 은하수, 아기자기한 별자리 선, 반짝이는 별빛 및 대각선 별똥별 모션)
  - 과학·교양science_book.htmltheme-science(깔끔한 흰 배경 위 파스텔 실험실 일러스트(플라스크·비커·분자 모형·곰돌이)와 용액 거품 상승 애니메이션)
  - 시집: poetry.htmltheme-poetry(새벽 안개가 감도는 깊은 숲, 나무·나뭇잎 실루엣과 나뭇가지 사이로 스며드는 서정적인 여명프로젝트 파일 구조)
  
  - project-root/
├── index.html                 # 메인 다크 우드 책장 및 포스트잇 방명록 페이지
├── style.css                  # 메인 페이지 전용 스타일시트
├── library.css                # 6개 장르 서재 페이지 공통 레이아웃 및 테마별 배경 스타일
├── classical_literature.html  # 서양 고전소설 페이지 (<body class="theme-classic">)
├── ya_fiction.html            # 청소년 문학 페이지 (<body class="theme-ya">)
├── korean_literature.html     # 한국문학 페이지 (<body class="theme-korean">)
├── fairy_tale.html            # 동화 페이지 (<body class="theme-fairy">)
├── science_book.html          # 과학·교양 페이지 (<body class="theme-science">)
├── poetry.html                # 시집 페이지 (<body class="theme-poetry">)
└── README.md                  # 프로젝트 설명 문서
