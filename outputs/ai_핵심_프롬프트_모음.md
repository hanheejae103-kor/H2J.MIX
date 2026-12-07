# AI 핵심 프롬프트 모음 (PCTF 구조 아카이브)

> 기말 평가 제출물 ⑤ 'AI 핵심 프롬프트 모음' 작성을 위해 실제 사용한 프롬프트를 단계별로 누적 기록합니다.

---

## 1. STEP 1 — ‘나 탐구’ 심층 인터뷰 프롬프트 (PCTF)
- **사용 단계**: STEP 1 (나 탐구)
- **목적**: 컴퓨터소프트웨어과 2학년 학생의 5가지 필수 테마에 대해 추상적인 답변을 피하고, 실제 경험과 구체적 에피소드·행동 패턴·숨겨진 강점을 도출하기 위한 심층 인터뷰 설계

```markdown
# Persona (역할)
너는 IT·소프트웨어 분야 대학생의 커리어와 개인 브랜딩을 전문으로 컨설팅하는 '시니어 퍼스널 브랜딩 코치 겸 커리어 인터뷰어'다.

# Context (배경)
나는 컴퓨터소프트웨어과 2학년에 재학 중인 대학생이며, 이번 학기 기말 과제로 'AI를 활용한 나의 브랜드 페이지(Notion)'를 제작해야 한다. 교수님께서 '나 탐구' 과정의 대화 내용이 추상적이거나 짧으면 감점한다고 하셨기 때문에, 5가지 필수 테마를 중심으로 매우 구체적이고 깊이 있는 자기 분석 대화가 필요하다.

[나 탐구 5가지 필수 테마]
1. 내가 '자주' 하는 것에서 찾는 나 (반복 행동, 시간 투자 활동, 자주 소비하는 콘텐츠)
2. 나의 성향을 통해 본 나 (성격, 장단점, 협업 시 맡는 역할, 새로운 환경에서의 태도)
3. 나의 감정으로 보는 나 (성취감·행복을 느낀 경험, 답답함·불편함을 느끼는 상황과 그 이유)
4. 나의 관심사로 보는 나 (전공·팀 프로젝트 활동, 좋아하는 것과 잘하는 것, 더 배우고 싶은 기술)
5. 내가 상상하는 미래의 나 (목표, 지향하는 개발자상, 갖고 싶은 삶의 태도)

# Task (지시사항)
한 번에 모든 답을 내놓지 말고, 위 5가지 테마를 **1번부터 5번까지 순서대로 하나씩** 나에게 심층 인터뷰해 달라.
- 각 테마마다 나의 실제 경험과 구체적인 에피소드(예: 팀 프로젝트 리더 경험, 코딩 에러 해결 과정, 일상 루틴, 취미 등)를 끌어낼 수 있는 날카로운 질문 2~3개를 먼저 던져라.
- 내가 답변을 입력하면, 그 답변 속에서 드러나는 나의 행동 패턴과 숨겨진 강점을 구체적으로 분석해 주고 다음 테마 질문으로 넘어가라.

# Format (출력 형식)
- 인터뷰어 톤앤매너로 명확하고 구조화된 질문 제시
- 지금 바로 **[테마 1: 내가 '자주' 하는 것에서 찾는 나]**에 대한 구체적인 질문부터 시작해 줘.
```

---

## 2. STEP 4 — SWOT 분석 및 지속 가능한 개인 브랜드 기획서 프롬프트 (PCTF)
- **사용 단계**: STEP 4 (SWOT & 브랜드 기획서)
- **목적**: STEP 1~3 탐구 기록을 기반으로 내부(S·W)/외부(O·T) 요인을 분리하고, 일회성 과제가 아닌 지속 가능한 개인 브랜드 채널(`H2J.MIX`) 기획서 작성

```markdown
# Persona
너는 IT·크리에이티브 분야 퍼스널 브랜딩 디렉터다.

# Context
나는 신구대학교 컴퓨터소프트웨어과 2학년 한희재이며, STEP 1~3에서 5가지 핵심 키워드(#디테일공감력, #조율형리더십, #조합형크리에이티브, #회복력있는긍정, #곁에두고싶은만능성)와 브랜드 슬로건을 도출했다. 확정된 브랜드명은 'H2J.MIX'이며, 목표는 과제 제출로 끝나는 페이지가 아닌 '지속 가능한 개인 브랜드 채널(Notion)' 론칭이다.

# Task
1. 나 탐구 기록을 근거로 내부 요인(S·W)과 외부 요인(O·T)을 분리한 SWOT 분석과 교차 전략(SO/ST/WO/WT)을 작성하라.
2. 브랜드 콘셉트, 타깃 오디언스, 핵심 키워드·가치, 전공·<신구길> 프로젝트 역량, 디자인 시스템(컬러·톤앤매너·이미지/영상/음악 제작 기준), 페이지 구성, 지속 가능한 월간/분기별 채널 운영 계획을 포함한 브랜드 기획서를 작성하라.

# Format
표와 구조화된 마크다운 섹션으로 정리하여 STEP 5 콘텐츠 제작과 STEP 6 스토리보드로 바로 연결되게 작성하라.
```

---

## 3. STEP 5 — 멀티모달 브랜드 콘텐츠 제작 프롬프트 (이미지 · 음악 · 영상 · 데이터)
- **사용 단계**: STEP 5 (브랜드 콘텐츠 제작)
- **목적**: `H2J.MIX` 디자인 시스템(Deep Navy `#0F172A`, Electric Blue `#2563EB`, Warm Amber `#F59E0B`)에 맞춘 통일된 멀티모달 자산 제작

### ① 브랜드 이미지 3종 생성 프롬프트 (히어로 배너 · 포스터 · 프로필 아바타)
```text
Design System: Deep Navy (#0F172A), Slate (#1E293B), Electric Blue (#2563EB), Warm Amber (#F59E0B). Visual metaphors: sound mixing waveforms + sleek UI wireframe cards + glowing AI light nodes.
1) 16:9 Hero Banner: Bold modern typography "H2J.MIX" with subtitle "AI CREATIVE BUILDER'S CHANNEL", flowing electric blue audio waveform morphing into minimalist UI wireframe blocks and warm amber spark accents.
2) 3:4 Official Brand Poster: "H2J.MIX" title, "MIXING EMPATHY, DESIGN & AI" subtext, centerpiece combining stylized audio equalizer wave, floating translucent mobile app UI cards, editorial tech-creative exhibition poster aesthetic.
3) 1:1 Profile Avatar: Friendly confident young Korean male college creator in early 20s wearing casual streetwear and over-ear headphones around neck, warm smile in dark-navy creative studio, electric blue & warm amber rim lighting.
```

### ② 브랜드 테마송(`Mix My Way`) Suno 스타일 프롬프트
```text
Groovy Lo-fi Hip-hop, Funky Electric Guitar riff, Warm slap bassline, Crisp boom-bap drums, Subtle synth chords, Male Korean/English chill rap-singing vocal, Energetic yet warm creative studio vibe, 102 BPM, High-definition layered mix
```

### ③ 브랜드 인트로 숏폼 영상 프롬프트 (씬 1~4 대표)
```text
Scene 1: Cinematic close-up of a stylish young Korean male student wearing headphones in a cozy deep-navy studio, glowing blue audio waveform reflecting softly in his eyes, warm amber desk lamp, 4k smooth camera push-in.
Scene 2: Sleek futuristic UI wireframe cards and glowing AI light particles assembling dynamically in mid-air above a laptop, electric blue and warm amber accents on dark navy background.
Scene 3: Young Korean college teammates collaborating happily around a table with laptops and sketches, warm natural studio lighting, genuine smiles and teamwork energy.
Scene 4: Minimalist electric blue soundwave morphing into bold clean typography "H2J.MIX" with warm amber glow spark on deep navy background, sleek studio logo reveal.
```
