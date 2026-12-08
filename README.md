# Homepage Builder KR

Claude Code에서 한국어 홈페이지, 랜딩 페이지, 쇼핑몰, 포트폴리오를 만드는 스킬입니다. 요구사항 인터뷰부터 스택 선택, UI와 한국어 카피 작성, Supabase 연결, Vercel 배포까지 안내합니다. 결제가 필요한 프로젝트에는 토스페이먼츠 연동 가이드도 제공합니다.

## Claude Code에 설치

터미널에서 아래 명령을 실행합니다.

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/wonhp1/homepage-builder-kr.git "$HOME/.claude/skills/homepage-builder-kr"
```

Claude Code에서 `/homepage-builder-kr`를 입력하거나 “한국어로 회사 소개 사이트를 만들어줘”처럼 요청하면 요구사항 인터뷰로 시작합니다.

[feature-planner](https://github.com/wonhp1/claude-skills/tree/main/skills/feature-planner)가 설치되어 있으면 구현 계획을 세울 때 호출합니다. 해당 스킬이 없으면 내장된 간이 계획 절차를 사용합니다.

## 파일 구성

- [SKILL.md](SKILL.md) · 홈페이지 제작 워크플로
- [references/](references/) · 인터뷰 질문, 스택 선택, 섹션과 디자인, 한국어 카피, Supabase, 토스페이먼츠, Vercel 참고 문서

[원본 스킬](https://github.com/wonhp1/claude-skills/tree/12d00b00d7f489abf50cf936e36bc8fd5d130ec2/skills/homepage-builder-kr)
