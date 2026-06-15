---
version: alpha
name: Senior NotebookLM Manual
description: "시니어 대상 NotebookLM 웹교안을 위한 DESIGN.md. 큰 글씨, 높은 대비, 카드형 학습 흐름, 복사 가능한 프롬프트, 안전 안내를 우선한다."
colors:
  background: "#FBF9F4"
  surface: "#FFFFFF"
  surfaceMuted: "#F4F1EA"
  text: "#1D2630"
  textMuted: "#51606E"
  border: "#E7E2D7"
  teal: "#089AA2"
  tealDeep: "#105D58"
  coral: "#EF674F"
  gold: "#F1C46A"
  navy: "#0F2330"
  navyDark: "#0A1C26"
  white: "#FFFFFF"
typography:
  hero-title:
    fontFamily: "Pretendard, -apple-system, BlinkMacSystemFont, Apple SD Gothic Neo, Noto Sans KR, sans-serif"
    fontSize: "3.875rem"
    fontWeight: 900
    lineHeight: 1.12
    letterSpacing: "-0.035em"
  h2:
    fontFamily: "Pretendard, -apple-system, BlinkMacSystemFont, Apple SD Gothic Neo, Noto Sans KR, sans-serif"
    fontSize: "1.75rem"
    fontWeight: 800
    lineHeight: 1.35
    letterSpacing: "-0.02em"
  h3:
    fontFamily: "Pretendard, -apple-system, BlinkMacSystemFont, Apple SD Gothic Neo, Noto Sans KR, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 800
    lineHeight: 1.45
  body:
    fontFamily: "Pretendard, -apple-system, BlinkMacSystemFont, Apple SD Gothic Neo, Noto Sans KR, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.82
  small:
    fontFamily: "Pretendard, -apple-system, BlinkMacSystemFont, Apple SD Gothic Neo, Noto Sans KR, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 700
    lineHeight: 1.5
  code:
    fontFamily: "SF Mono, Menlo, Consolas, monospace"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.65
rounded:
  sm: "8px"
  md: "12px"
  lg: "16px"
  pill: "999px"
spacing:
  xs: "6px"
  sm: "10px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  section: "44px"
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    typography: "{typography.body}"
  hero:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.white}"
    padding: "60px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.lg}"
    padding: "32px"
  part-label:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.gold}"
    typography: "{typography.small}"
    rounded: "{rounded.pill}"
    padding: "8px"
  prompt-card:
    backgroundColor: "#EAF7F7"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "18px"
  button-primary:
    backgroundColor: "{colors.tealDeep}"
    textColor: "{colors.white}"
    rounded: "{rounded.pill}"
    padding: "14px"
  note:
    backgroundColor: "#FFF7E3"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "18px"
---

## Overview

이 디자인 시스템은 시니어 학습자가 NotebookLM을 따라 하며 익히는 웹교안을 위한 것이다. 목표는 화려함보다 읽기 쉬움, 클릭 경로의 명확성, 반복 가능한 실습 구조다.

페이지는 어두운 네이비 히어로, 흰색 요약 밴드, 좌측 고정 목차, 파트별 카드, 복사 가능한 프롬프트 카드, 안전 안내 박스로 구성한다.

## Colors

- **Background:** 따뜻한 종이색 배경으로 장시간 읽어도 부담을 줄인다.
- **Navy:** 히어로, 라벨, 표 헤더에 사용해 구조를 잡는다.
- **Teal / Teal Deep:** 학습 포인트, 링크, 주요 버튼에 사용한다.
- **Coral:** 단계 번호, 프롬프트 제목, 주의가 필요한 실습 포인트에 제한적으로 사용한다.
- **Gold:** PART 라벨과 히어로의 보조 강조색으로 사용한다.

## Typography

시니어 대상이므로 본문 기본 크기는 18px 이상을 권장한다. 줄 간격은 1.75 이상, 제목은 굵고 명확하게 둔다. 전문 용어보다 쉬운 설명을 먼저 배치한다.

## Layout

최대 폭은 1160px, 좌우 여백은 24px을 기본으로 한다. 데스크톱에서는 230px 목차와 본문 1열을 사용하고, 모바일에서는 목차를 본문 위로 올린다.

## Elevation & Depth

카드는 얕은 그림자와 1px border로 구분한다. 시니어 학습자가 영역을 쉽게 인식하도록 카드 간격을 넉넉히 둔다.

## Shapes

카드는 16px radius, 프롬프트와 안내 박스는 12px radius, 버튼과 파트 라벨은 pill 형태를 사용한다.

## Components

- **Hero:** 강의 제목, 대상, 핵심 약속, CTA 버튼을 제공한다.
- **Summary Band:** 파트 수, 프롬프트 수, 강의 성격을 숫자로 요약한다.
- **Sticky TOC:** 긴 교안에서 현재 위치를 찾는 길잡이다.
- **Chapter Card:** 한 파트는 하나의 카드로 구성하고 PART 라벨, H2, H3, 설명, 실습을 포함한다.
- **Prompt Card:** 모든 프롬프트는 독립적으로 복사 가능해야 한다.
- **Note:** 개인정보, 저작권, 계정, 서비스 한도처럼 실수하면 안 되는 내용을 분리한다.

## Do's and Don'ts

### Do

- 큰 글씨와 높은 대비를 유지한다.
- 클릭 경로는 번호 목록으로 쓴다.
- 한 파트마다 강사 설명, 실습, 복습 포인트를 둔다.
- 프롬프트는 바로 복사해도 작동하는 완성형 문장으로 쓴다.

### Don't

- 한 카드에 너무 많은 버튼이나 색상을 넣지 않는다.
- 민감한 개인정보를 예시로 넣지 않는다.
- 서비스 한도처럼 변할 수 있는 내용은 기준일을 표시한다.
- 출처 확인 없이 AI 답변을 확정 정보처럼 표현하지 않는다.
