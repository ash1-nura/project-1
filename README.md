# 후성유전학: 세대 간 대사 후성유전 상속

**Transgenerational Metabolic Epigenetic Inheritance**

완전한 프레젠테이션 - 12개의 슬라이드

## 📊 슬라이드 구성

### Slide 1: Title Slide
- 제목: Transgenerational Metabolic Epigenetic Inheritance
- 부제: How parental metabolic stress rewrites the next generation's epigenome
- 키워드: Metabolism · Epigenetics · Germline transmission

### Slide 2: Introduction - Överkalix Hook
- 1890년대 스웨덴 오버칼릭스 코호트
- 증조할아버지의 식량 잉여 → 손자의 심혈관질환 사망률 ↗4배
- 공유 환경 없음 · DNA 돌연변이 없음 · "무엇이 이 기억을 전달했는가?"

### Slide 3: Background - Metabolism writes the epigenome
- 대사 중간산물이 후성유전 효소의 직접적 기질
- SAM → DNMT → DNA methylation
- Acetyl-CoA → HAT/HDAC → Histone acetylation
- α-Ketoglutarate → TET/KDM → DNA & histone demethylation

### Slide 4: Background - Reprogramming barrier
- 2가지 소거(erasure) 파동 (수정 · PGC 형성)
- 그럼에도 불구하고 생존하는 것: 3가지 캐리어
  - ① DNA methylation (Imprinted loci, IAP retrotransposons)
  - ② Histone marks (유지된 뉴클레오솜, H3K4me3)
  - ③ Sperm small RNAs (miRNA, piRNA, tsRNA)

### Slide 5: Mechanism ① - DNA Methylation
- IGF2/H19 DMR: 각인(imprinting) 부위는 소거 저항
- IAP 레트로바이러스: Agouti 마우스 모델 (외투색 · 비만)
- 인간 증거: Dutch Hunger Winter (1944-45 기근 노출 → 60년 후 IGF2 DMR 메틸화 ↓)

### Slide 6: Mechanism ② - Histone Marks
- 신화 버스트: 정자는 후성유전 백지장이 아님
- 정자의 10-15% 뉴클레오솜이 발생학적 위치에서 유지됨
- Carone et al. 2010: 저단백 식이 → 정자 H3K4me3↓ → F1 간 지질 합성 변화
- Siklenka et al. 2015: KDM1A 과발현 → H3K4me2/3 전역 감소 → F1·F2 발생 결함

### Slide 7: Mechanism ③ - Sperm Small RNAs
- 부고환: 실시간 환경 인코딩 (식이 → RNA 프로필 변화)
- 주사 실험 증명 (Chen et al. 2016): HFD 정자 tsRNA → 정상 접합자 → F1 대사 장애 재현
- RNA (신호) → DNMT3A/3B → DNA methylation (영구 고정)

### Slide 8: Integration - Cooperative model
- "RNA signals · Histones scaffold · DNA methylation locks"
- 3가지 캐리어가 협력: RNA(초기) → Histone(구조) → DNA methylation(안정화)
- 생식 프로그래밍 소거 장벽 통과 → 자손 대사 표현형 결정

### Slide 9: Evidence - Human data
- **Dutch Hunger Winter**: 1944-45 기근 노출 → 2008년 혈액 DNA methylation 측정 → IGF2 DMR ↓
- **Överkalix Cohort**: G0(할아버지) 식량 잉여 → G1(아버지) 미노출 → G2(손자) 심혈관질환 ↗4배
  - 성별-특이적, 부계 전달 → 진정한 세대 간 전달

### Slide 10: Causal Proof - Animal models
- **Skinner et al. 2005**: 빈클로졸린 노출 → F1-F4 정자 DNA methylation 변화 → F3 세대 정자형성 결함 (직접 노출 없음)
- **Chen/Sharma et al. 2016**: HFD 정자 tsRNA 주사 → F1 대사 장애 재현 (대조 RNA는 정상)
- "결론: 정자의 후성유전 표지가 세대 간 대사 표현형 전달에 충분"

### Slide 11: Implications & Limitations
**임플리케이션:**
- 누락된 유전율 채우기 (T2DM · 비만 GWAS 설명 불가분)
- 부계 착상 전 건강 중요성 (정자 후성유전체 수개월 전 변화)
- 가역성 & 임상 기회 (Agouti: 메틸 공여자 보충 → 메틸화 회복 → 표현형 역전)

**제한점:**
- 인간 기전적 증거 어려움 (EWAS = 상관, 인과 아님)
- 캐리어 계층 불명확 (3가지 중 어느 것이 지배적?)
- 세대 간 vs. 진정한 세대 간 구분 어려움

### Slide 12: Conclusion
- **핵심 메시지 3가지:**
  - ① 대사 상태 → 정자 후성유전 표지 (DNA methylation · H3K4me3 · tsRNA)
  - ② 표지가 재프로그래밍 통과 (3가지 협력 캐리어)
  - ③ 자손 대사 표현형은 후성유전적으로 프로그래밍됨 - 가역 가능성
- **종료 인용:**
  "The germline is not just a genetic archive – it is an epigenetic memory of everything the parent has lived through."
- 주요 참고: Bygren 2002, Heijmans 2008, Carone 2010, Skinner 2005, Chen/Sharma 2016

---

## 🚀 설치 및 실행

### 요구사항
- Node.js 14+
- npm 또는 yarn

### 설치
```bash
npm install
```

### 프레젠테이션 생성
```bash
npm start
```

또는

```bash
node generate.js
```

결과 파일: `transgenerational_epigenetics.pptx`

---

## 📝 파일 구조

```
project-1/
├── generate.js          # 완전한 프레젠테이션 생성 스크립트 (12 슬라이드)
├── package.json         # 의존성 정의
└── README.md           # 이 파일
```

---

## 🎨 디자인 특징

- **색 팔레트**: 진한 네이비(제목) · 틸(메커니즘) · 앰버(증거) · 산호(결론)
- **레이아웃**: 16:9 와이드스크린
- **타이포그래피**: Calibri 폰트, 계층적 크기
- **시각 요소**: 배지, 아이콘, 도표, 타임라인, 다이어그램

---

## 📚 참고 문헌

1. Bygren et al. 2002. *Eur. J. Human Genetics*
2. Heijmans et al. 2008. *PNAS*
3. Carone et al. 2010. *Cell*
4. Skinner et al. 2005. *Science*
5. Chen et al. 2016. *Science*
6. Sharma et al. 2016. *Science*
7. Beck & Skinner 2021. *Epigenetics & Chromatin*

---

## ✨ 추가 커스터마이징

`generate.js`의 색상 팔레트(C 객체)를 수정하여 색상 조정 가능:
- `C.dark`, `C.teal`, `C.amber` 등 HEX 코드 변경
- 발표자 정보, 기관명, 날짜 업데이트 가능

---

**License**: MIT

**Created**: 2026-05-19
