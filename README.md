# 극장 미리보기 — 전라·광주

공연자가 극장에 가기 전에 **온라인 리허설**을 하는 웹 도구 — 도착해서 당황하지 않게.
실제 극장의 공개 도면·기술자료·사진으로 무대·객석·배튼·조명 걸이를 3D로 세우고, 오브제를 올리고, 막을 걸고, 조명을 켜고, 객석을 채워 앉아 보고, 장면을 넘겨 본다.

**바로 써 보기: https://amomentlab.github.io/theater-preview-honam/** — 설치 없이 휴대폰·컴퓨터 브라우저에서 열린다. 만든 것은 그 브라우저에만 저장되고 어디로도 보내지 않는다.

**써 보고 의견 주세요:** [의견 보내기(GitHub 이슈)](https://github.com/amomentlab/theater-preview-honam/issues/new) — 틀린 극장 치수, 없는 극장·악기, 막힌 곳, 바라는 기능 무엇이든.

## 쓰는 법
첫 화면 **«우리 공연 올려 보기»** 를 누르면 다섯 화면이 차례로 묻는다: **극장 → 무대에 설 사람(배우·국악 편성) → 세트 크기 → 빛 → 확인.** 마지막에 «올려 보기»를 누르면 그대로 무대가 서고, 극장에 맞는지(양옆·뒤·위 여유)가 바로 나온다.
그 뒤로는 위쪽 다섯 단계 **1 극장 → 2 무대 → 3 조명 → 4 장면 → 5 점검** 에서 고친다. 처음이면 첫 화면의 «예시 공연»부터 본다.

### 만들어 보기
- **다르게 보기**(무대 오른쪽 아래) — 같은 무대를 대형·분위기·각도를 바꿔 여섯 안으로 보여 준다. 누르면 무대에 올라가고, 고르기 전에는 무대가 그대로다
- **대형**(2 무대) — 한 줄·사선·V자·반원·원진·을자진·오방진 등 14가지로 한 번에 세운다. «다음 장면으로 만들기»를 켜면 걸어서 바뀌는 장면이 된다. 진풀이 5종(원진·을자진·방울진·오방진·장사진)의 자리 모양은 [가정]
- **분위기**(3 조명) — 한낮·달밤·굿판·그림자 등 9가지 빛
- **대본에서 장면 나누기**(4 장면) — 대본을 붙여 넣으면 장면·대사·지문·등장인물로 나눈다. «1장»·«S#1»·«1-1»·«# 제목»·«프롤로그»에서 나누고, 대사는 «이름: 대사»로 읽는다. 대사 시간은 분당 300자 [가정]
- **장면판**(4 장면) — 장면마다 그림·대사·소리·메모. 인쇄/PDF
- **영상으로 저장**(4 장면) — 1080p·초당 30장 MP4. 가로·세로·정사각, 대사 자막, 넣어 둔 음악. 장면마다 각도를 기억시킬 수 있다
- **시안**(맨 위) — 무대를 통째로 40개까지 담아 두고 둘을 나란히 비교한다. 다른 시안·예시·파일을 열 때는 하던 작업이 저절로 담긴다(최근 20개). 이 브라우저에만 저장된다
- **네 자리에서 보기**(1 극장 ▸ 객석에 앉아 보기) — 앞·가운데·뒤·끝자리에서 동시에

### 함께 보기
- **공유**(맨 위 · 좁은 화면은 5 점검 맨 아래) — 무대·객석·평면·점검을 모은 그림 한 장, 보기 전용 링크(장면의 대사는 들어가고 대본 원문·시안·음악·연락처·장면판의 소리와 메모는 빠진다), 무대 파일
- **테크니컬 라이더**(더 보기) — 무대에서 자동으로 채운 한국어·영어 라이더. 워드/PDF

### 단계별로 자세히
- **1 극장** — 극장 선택 (처음엔 한국소리문화의전당 모악당이 열린다 · 목록에 없으면 «치수로 만들기»)
   - **이 공연을 다른 극장으로 옮기기** — 사람·세트·막·조명·장면을 통째로 옮기고 안 맞는 것을 알려 준다. «치수 그대로» / «무대에 맞춰»(간격만 줄임). «이 극장을 옮기기 전으로»로 되돌린다
- **2 무대 ▸ 사람·국악기·세트** 올리기 — 버튼 → 무대 클릭으로 놓고 끌어서 이동, R 돌리기, ⌘D(Ctrl+D) 복제, ⌘Z(Ctrl+Z)·«↶ 되돌리기». 놓은 것을 클릭하면 오른쪽 위 편집 카드
   - 배우: 키(1.0~2.1m)·성별·서기/앉기(책상다리)·옷 색
   - 국악기·전통 오브제·마이크 84종 + «편성 한 번에»(사물놀이 앉은반·판소리·산조·삼현육각·판굿 원진·**부채춤 군무**·**기악합주**). 부채춤은 대형을 바꾸며 춤추고 판굿은 원을 돌며 친다 — 평면도와 고른 사람은 «시작 자리»로 보인다. 움직임은 실제 안무·가락을 옮긴 것이 아니라 [가정]. 자료 `assets/gugak.json` (* = 치수 일부 추정)
   - 악기를 놓으면 **연주자가 바닥에 앉아 함께** 나온다(들고 치거나 메는 악기·큰 틀 북은 서서). 자리 = 방석 / 대나무 돗자리 / 의자, 연주자 없이 악기만 놓기도 된다
   - 병풍(산수·글씨·모란·십장생·일월오봉·책가도·묵죽·흰 무지), 2폭 가리개, 대발, 대자리·화문석·멍석
- **2 무대 ▸ 막·현수막** 무대미술 걸기(배튼 행잉) — 배경막·샤막·머리막·다리막·현수막·걸린 세트 판·매단 소품. 버튼 → 위에서 본 평면에서 배튼(파란 = 막·세트용, 주황 = 조명용) 클릭
   - 편집 카드: «내리기/끝까지 올리기», 아래 끝 높이, 크기, **그림 입히기**(도안·사진을 막에)
   - «끝까지 올리면 객석에서 보임/안 보임» — 가장 불리한 좌석의 눈에서 프로시니엄 윗선·머리막 아래 끝을 지나는 시선으로 계산(좌우는 무시)
   - 배튼 최고 높이는 자료가 없으면 «그리드 아래 1.2m» [가정]
- **3 조명** 켜 보기 — «기본 조명 자동 걸기»(무대 6구역 앞조명 + 뒷조명 3, 45°에 가까운 걸이 자동 선택) 또는 «+ 조명기 걸기»로 한 대씩. 종류·밝기·컬러 필터·포커스 → «공연처럼 보기». 빛 밝기는 화면용 상대값(조도 아님)
   - **워크 라이트**(L 키 · 무대 작업등)와 **객석등**(H 키)을 따로 켜고 끈다 · «공연처럼 보기» · 블랙아웃(B 키)
   - **무빙라이트 6대 걸기** → 모으기·부채꼴·좌우·원 그리기·물결·배우 따라가기·무늬·색·멈추기. 줌·포커스는 편집 카드에서
   - 팔로우 스팟 · 호리존트 · 헤이즈(빛줄기) · 주막 여닫기. 극장 보유 대수와 «보유보다 많이 걸었음» 경고(공개 장비 목록 기준, 분류 일부 [가정])
- **1 극장 ▸ 객석에 앉아 보기** 관객 채우기 — 관객 0~100%(앞줄부터 / 가운데부터 / 고르게). 객석 시점(3)에서 «이 자리 시야 재기» → 무대 바닥(배우 발)·얼굴 높이(1.5m) 표본 35점 중 몇 % 보이는지(앞사람 머리·단·난간·세트 가림 포함, 초록 = 보임 / 빨강 = 가림)
- **4 장면** 넘기기(큐) — 배우·세트 위치, 막 높이, 조명 밝기·색·포커스·줌·무늬·움직임, 워크 라이트·객석등, 주막을 «+ 지금 상태를 장면으로». «GO»(G 키)로 다음 장면까지 정한 초 동안 바뀐다. 장면은 자동저장·내보내기에 포함
   - 장면 사이에 서 있는 배우는 새 자리까지 **걸어서** 간다. 배우를 고르고 «길 찍기»로 지나갈 자리를 찍는다. 너무 빠르거나, 부딪히거나, 무대 밖이면 ⚠️ 가 뜬다
   - **이어서 보기**(P 키) — 처음부터 끝까지 시간대로 돌려 전체 길이를 본다. «음악 넣기» 뒤 «GO 찍기»를 누르고 들으면서 G 를 누르면 장면 길이가 음악에 맞춰진다(음악 파일은 이 브라우저에만 저장, 내보내기에 안 들어감)
- **5 점검** 내 공연에 맞나? — 세트 크기·필요 객석·조명 대수·매달 높이 → 극장별 ✅/⚠️/⛔ + 여유 치수 + 비교표 · **무대 마킹표**(바닥에 테이프 붙일 모서리 좌표와 축척 도면, A4·A3 인쇄)
- **1 극장 ▸ 도면 깔기**(고급): 도면 이미지 → 두 점 축척 → 무대 중앙 찍기
- 화면 아래 보기 단추: 평면(1) · 3D(2) · 객석 시점(3) · 걸어보기(4, W·A·S·D) · 객석 시점 빠른 버튼(맨 앞 가운데·한가운데·맨 뒤·앞쪽 맨 끝·2층 맨 앞)

## 실행
정적 파일이다. 아무 정적 호스팅(GitHub Pages 등)에 폴더째 올리거나, 로컬에서 `열기.command`(맥) 또는
`python3 -m http.server` 후 `http://localhost:8000/index.html`. (GLB 를 읽으므로 `file://` 로 직접 열면 극장 모델이 안 뜬다)

## 극장 (60곳 — 광주 11 · 전북 26 · 전남 23)
좌석 = 모델 좌석(공식 좌석) · 가정 = 공개 자료에 없어 [가정]으로 둔 값의 수 · 조사 노트 `venues/<id>/조사.md`. 공개 도면·기술자료·사진으로 세운 것이라 실제와 다를 수 있다 — 대관 전 극장 기술팀과 확인한다.
다른 지역: [서울·경기·인천](https://amomentlab.github.io/theater-preview/) · [강원·충청](https://amomentlab.github.io/theater-preview-gangwon-chungcheong/) · [대구·경상·부산·울산](https://amomentlab.github.io/theater-preview-yeongnam/) · [제주](https://amomentlab.github.io/theater-preview-jeju/)

### 광주 (11곳)
- 광산문화예술회관 공연장 (Gwangsan Culture & Art Center Theater) · 광산구 — 좌석 548석(공식 548) · 가정 13건 · `gwangsan_arts`
- 광주남구문화예술회관 공연장 · 남구 — 좌석 366석(공식 366) · 가정 38건 · `gj_namgu_arts`
- 빛고을시민문화관 공연장 (Bitgoeul Citizen Cultural Center Theater) · 남구 — 좌석 715석(공식 715) · 가정 14건 · `bitgoeul_civic`
- 국립아시아문화전당 극장3 (ACC Theater 3, 시민이용 소극장) · 동구 — 좌석 248석(공식 248) · 가정 2건 · `acc_theater3`
- 국립아시아문화전당 예술극장 극장2 (ACC Theater 2) · 동구 — 좌석 512석(공식 512) · 가정 7건 · `acc_theater2`
- 광주 북구문화센터 공연장 (Buk-gu Culture Center Concert Hall) · 북구 — 좌석 360석(공식 360) · 가정 7건 · `gj_bukgu_culture`
- 광주예술의전당 대극장 (Gwangju Arts Center Grand Theater) · 북구 — 좌석 1501석(공식 1501) · 가정 75건 · `gjart_grand`
- 광주예술의전당 소극장 · 북구 — 좌석 464석(공식 464) · 가정 49건 · `gjart_small`
- 5·18기념문화센터 민주홀 (May 18 Memorial Culture Center Minju Hall) · 서구 — 좌석 793석(공식 793) · 가정 28건 · `may518_minju`
- 광주학생교육문화회관 공연장 (Gwangju Student Education & Culture Center Hall) · 서구 — 좌석 501석(공식 501) · 가정 24건 · `gecs_hall`
- 서빛마루문화예술회관 공연장 · 서구 — 좌석 300석(공식 300) · 가정 10건 · `seobit_maru`

### 전북 (26곳)
- 고창문화의전당 대극장 (Gochang Culture Center Grand Hall) · 고창군 — 좌석 633석(공식 633) · 가정 8건 · `gochang_culture_grand`
- 군산예술의전당 대공연장 (Gunsan Arts Center Grand Theater) · 군산시 — 좌석 1200석(공식 1200) · 가정 47건 · `gunsan_arts_grand`
- 군산예술의전당 소공연장 (Gunsan Arts Center Small Theater) · 군산시 — 좌석 450석(공식 450) · 가정 33건 · `gunsan_arts_small`
- 김제문화예술회관 대공연장 (Gimje Culture & Art Center Grand Hall) · 김제시 — 좌석 495석(공식 495) · 가정 9건 · `gimje_arts_grand`
- 김제문화예술회관 소공연장 · 김제시 — 좌석 230석(공식 230) · 가정 18건 · `gimje_arts_small`
- 국립민속국악원 예원당 (National Gugak Center Namwon, Yewondang) · 남원시 — 좌석 539석(공식 532) · 가정 5건 · `namwon_gugak_yewondang`
- 국립민속국악원 예음헌 (National Gugak Center Namwon, Yeeumheon) · 남원시 — 좌석 88석(공식 88) · 가정 8건 · `namwon_gugak_yeeumheon`
- 춘향문화예술회관 대극장 (Chunhyang Culture & Art Center Grand Hall) · 남원시 — 좌석 704석(공식 704) · 가정 11건 · `namwon_chunhyang_grand`
- 완주향토예술문화회관 공연장 (Wanju Local Arts Center Theater) · 완주군 — 좌석 200석(공식 200) · 가정 6건 · `wanju_hyangto_hall`
- 솜리문화예술회관 소공연장 (Somri Arts Center Small Theater) · 익산시 — 좌석 242석(공식 242) · 가정 25건 · `iksan_somri_small`
- 솜리문화예술회관 중공연장 (Somri Culture & Arts Center Medium Hall) · 익산시 — 좌석 562석(공식 562) · 가정 17건 · `iksan_somri_mid`
- 익산예술의전당 대공연장 (Iksan Arts Center Grand Theater) · 익산시 — 좌석 1103석(공식 1103) · 가정 52건 · `iksan_arts_grand`
- 국립무형유산원 얼쑤마루 대공연장 (National Intangible Heritage Center, Eolssumaru Grand Theater) · 전주시 — 좌석 398석(공식 398) · 가정 61건 · `nihc_grand`
- 국립무형유산원 얼쑤마루 소공연장 (National Intangible Heritage Center, Eolssumaru Small Theater) · 전주시 — 좌석 184석(공식 184) · 가정 35건 · `nihc_small`
- 우진문화공간 예술극장 (Woojin Cultural Space Art Theater) · 전주시 — 좌석 164석(공식 164) · 가정 11건 · `woojin_theater`
- 전북대학교 삼성문화회관 건지아트홀 (JBNU Samsung Cultural Center, Geonji Art Hall) · 전주시 — 좌석 184석(공식 184) · 가정 21건 · `jbnu_samsung_geonji`
- 전북대학교 삼성문화회관 영산홀 (Jeonbuk National University Samsung Cultural Center, Yeongsan Hall) · 전주시 — 좌석 1481석(공식 1469) · 가정 45건 · `jbnu_samsung_yeongsan`
- 전북특별자치도예술회관 공연장 (Jeonbuk State Art Center Theater) · 전주시 — 좌석 300석(공식 300) · 가정 9건 · `jeonbuk_arts_hall`
- 전주덕진예술회관 공연장 (Jeonju Deokjin Arts Hall) · 전주시 — 좌석 494석(공식 494) · 가정 18건 · `jeonju_deokjin_arts`
- 전주학생교육문화관 공연장 (Jeonju Student Education & Culture Center Hall) · 전주시 — 좌석 1162석(공식 1162) · 가정 14건 · `jeonju_student_edu_hall`
- 전주한벽문화관 한벽공연장 (Jeonju Hanbyeok Cultural Center Concert Hall) · 전주시 — 좌석 230석(공식 230) · 가정 9건 · `jeonju_hanbyeok_hall`
- 한국소리문화의전당 명인홀 (Sori Arts Center of Jeollabuk-do, Myeongin Hall) · 전주시 — 좌석 206석(공식 206) · 가정 16건 · `sori_myeongin`
- 한국소리문화의전당 모악당 (Sori Arts Center of Jeollabuk-do, Moak Hall) · 전주시 — 좌석 2037석(공식 2037) · 가정 9건 · `sori_moak`
- 한국소리문화의전당 연지홀 (Sori Arts Center of Jeollabuk-do, Yeonji Hall) · 전주시 — 좌석 666석(공식 666) · 가정 33건 · `sori_yeonji`
- 정읍 연지아트홀 · 정읍시 — 좌석 199석(공식 199) · 가정 24건 · `jeongeup_yeonji`
- 정읍사예술회관 공연장 · 정읍시 — 좌석 596석(공식 596) · 가정 29건 · `jeongeup_arts`

### 전남 (23곳)
- 강진아트홀 대공연장 (Gangjin Art Hall Grand Hall) · 강진군 — 좌석 704석(공식 704) · 가정 13건 · `gangjin_arthall`
- 고흥문화회관 동초 김연수실 (Goheung Culture Center Kim Yeon-su Hall) · 고흥군 — 좌석 574석(공식 574) · 가정 30건 · `goheung_kimyeonsu`
- 곡성레저문화센터 동악아트홀 (Gokseong Leisure & Cultural Center Dongak Arts Hall) · 곡성군 — 좌석 420석(공식 420) · 가정 20건 · `gokseong_dongak`
- 광양시문화예술회관 대공연장 (Gwangyang Culture & Art Center Grand Hall) · 광양시 — 좌석 484석(공식 484) · 가정 12건 · `gwangyang_arts_grand`
- 광양시문화예술회관 소공연장 (Gwangyang Culture & Art Center Small Hall) · 광양시 — 좌석 189석(공식 189) · 가정 10건 · `gwangyang_arts_small`
- 나주문화예술회관 · 나주시 — 좌석 541석(공식 541) · 가정 22건 · `naju_arts`
- 목포문화예술회관 공연장 (Mokpo Culture & Arts Center Performance Hall) · 목포시 — 좌석 629석(공식 629) · 가정 12건 · `mokpo_arts_hall`
- 목포시민문화체육센터 대공연장 (Mokpo Citizen Culture & Sports Center Main Hall) · 목포시 — 좌석 1203석(공식 1207) · 가정 16건 · `mokpo_civic_sports_grand`
- 목포시민문화체육센터 소공연장 · 목포시 — 좌석 394석(공식 394) · 가정 31건 · `mokpo_civic_small`
- 남도소리울림터 공연장 (Namdo Sori Ullimteo Theater) · 무안군 — 좌석 558석(공식 558) · 가정 11건 · `namdo_sori_ullimteo`
- 보성군문화예술회관 공연장 (Boseong Arts Center Theater) · 보성군 — 좌석 498석(공식 502) · 가정 9건 · `boseong_arts`
- 순천문화예술회관 대극장 (Suncheon Culture & Arts Center Grand Theater) · 순천시 — 좌석 914석(공식 926) · 가정 21건 · `suncheon_arts_grand`
- 순천문화예술회관 소극장 · 순천시 — 좌석 152석(공식 152) · 가정 8건 · `suncheon_arts_small`
- GS칼텍스 예울마루 대극장 (GS Caltex Yeulmaru Grand Theater) · 여수시 — 좌석 1021석(공식 1021) · 가정 8건 · `yeulmaru_grand`
- GS칼텍스 예울마루 소극장 (GS Caltex Yeulmaru Small Theater) · 여수시 — 좌석 302석(공식 302) · 가정 4건 · `yeulmaru_small`
- 전남학생교육문화회관 공연장 · 여수시 — 좌석 346석(공식 346) · 가정 38건 · `jsecc_hall`
- 영광예술의전당 대공연장 (Yeonggwang Culture & Arts Center Grand Hall) · 영광군 — 좌석 579석(공식 579) · 가정 14건 · `yeonggwang_arts_grand`
- 장흥문화예술회관 대공연장 (Jangheung Culture & Arts Center Grand Hall) · 장흥군 — 좌석 496석(공식 496) · 가정 9건 · `jangheung_arts_grand`
- 국립남도국악원 진악당 · 진도군 — 좌석 504석(공식 504) · 가정 16건 · `namdo_gugak_jinak`
- 진도향토문화회관 대공연장 · 진도군 — 좌석 602석(공식 602) · 가정 40건 · `jindo_hyangto_grand`
- 해남문화예술회관 대공연장 (Haenam Culture & Art Center Grand Hall) · 해남군 — 좌석 698석(공식 700) · 가정 23건 · `haenam_arts_grand`
- 화순 하니움 문화스포츠센터 만연홀 · 화순군 — 좌석 160석(공식 160) · 가정 31건 · `hwasun_hanium_manyeon`
- 화순 하니움 문화스포츠센터 적벽실 · 화순군 — 좌석 717석(공식 715) · 가정 27건 · `hwasun_hanium`


## ⚠️ 고지
- 모델은 **실측이 아니다.** 공개 자료로 만든 추정 모델이며, 화면의 **(가정)·\*** 는 출처 없는 추정치다.
- 대관 결정 전 반드시 극장 대관·기술 담당에게 최신 도면·장비 목록을 받아 확인할 것.
- 극장 이름·자료의 권리는 각 극장에 있다. 이 도구는 비공식이며 극장과 무관하다.

## 출처·라이선스
- **코드**(index.html 등): MIT — `LICENSE`
- **직접 만든 모델·극장 모델·그림**: CC BY 4.0 — `LICENSE-ASSETS.md`. **AI로 만든 에셋은 예외**(아래 표시한 것): 이 앱과 함께 쓰는 것만 허용, AI 학습에 쓰기 금지
- 텍스처: Poly Haven·ambientCG — CC0 (`textures/CREDITS.md`). **예외: CGV 6관 모델 내장 이미지는 제작자가 Higgsfield 로 생성한 AI 이미지, 좌석은 Meshy 생성 메시 (CC0 아님)**
- 국악기·오브제 모델: 직접 제작(블렌더). **탈 3종·어·나각 모델과 병풍(글씨 제외)·북 용 그림은 AI 생성(Higgsfield) — 실존 유물의 복제가 아님, CC0 아님**
- 공연자 모델 5종: **AI 생성(참고 그림 Higgsfield, 입체 Meshy) 뒤 블렌더에서 뼈대 작업 — 실존 인물이 아님, CC0 아님.** 복색 세부와 장단 움직임은 가정
- 3D 라이브러리: three.js r160 (MIT, `vendor/three/LICENSE`) — 묶음에 포함, 인터넷 없이 동작
- 극장 자료: 각 극장 공식 기술자료·도면(대관 안내 공개본), 공식 사진 — `venues/<극장>/조사.md` 에 항목별 출처
- 품질 기준·검증 기록은 공개 저장소에 넣지 않았다(내부 작업 문서)
