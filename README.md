# llm-skills

LLM 에이전트(Claude, Codex 등)에 쓰는 스킬과 규칙 문서를 모아 둔 저장소입니다.
직접 만든 스킬은 `skills/`에 두고, 다른 저장소에 있는 스킬과 외부 스킬은 링크로만 정리합니다.

- **구분**: `내 스킬` 직접 만든 스킬, `외부` 다른 사람이 만든 스킬

## 행정

| 대상 | 이름 | 구분 | 설명 |
|---|---|---|---|
| XLSX, XLSM, CSV, TSV | [xlsx (Anthropic)](https://github.com/anthropics/skills/tree/main/skills/xlsx) | 외부 | 엑셀 출력 요구사항, 수식 재계산, openpyxl 주의사항을 다룹니다. |
| XLSX | [xlsx-editor](https://github.com/exploration-labs/nates-substack-skills/tree/main/xlsx-editor) | 외부 | 기존 엑셀 수정 워크플로와 검증 체크리스트를 다룹니다. |
| XLSX | [processing-excel-files](https://github.com/zgldh/xlsx-populate-skill) | 외부 | xlsx-populate로 서식을 보존하며 엑셀을 수정합니다. (MIT) |
| HWPX | [hwpx-autofill-conversion](skills/hwpx/hwpx-autofill-conversion) | 내 스킬 | hwpx 양식을 첨부하면 그 양식에 맞춰 주제를 작성합니다. ([참고 영상](https://www.youtube.com/watch?v=S7p8_jcwPo0)) |
| HWPX | [hwpx-proposal-polish](skills/hwpx/hwpx-proposal-polish) | 내 스킬 | 연구계획서와 결과보고서를 공문서 서식으로 작성하고 다듬습니다. 가운뎃점, AI 말투, 긴 문장을 정리하고 수치와 인용이 그대로인지 검증합니다. |
| HWPX | [gonggong_hwpxskills](https://github.com/Canine89/gonggong_hwpxskills) | 외부 | python-hwpx로 HWPX 문서를 생성, 읽기, 편집, 템플릿 치환합니다. 공문과 보고서 스타일 가이드가 함께 들어 있습니다. (라이선스 표기 없음) |
| HWP (3.x/5.x), HWPX, PDF, XLSX, DOCX | [kordoc](https://github.com/chrisryugj/kordoc) | 외부 | 오래된 HWP부터 HWPX까지 관공서 문서를 Markdown으로 파싱하고, 비교, 서식 채우기, 생성까지 합니다. (MIT) |
| 공문서 (한국어 글) | [korean-humanizer (im-not-ai)](https://github.com/epoko77-ai/im-not-ai) | 외부 | AI가 쓴 한국어 글을 사실과 수치는 그대로 두고 문체와 표현만 자연스럽게 다듬습니다. (MIT) |
| 공문서 (한국어 글) | [dedot](https://github.com/LilMGenius/paperthin/tree/main/skills/depth/dedot) | 외부 | 한국어 글의 가운뎃점(·)을 하나씩 검토하고, 고쳐야 할 곳에만 대체안을 제안합니다. (MIT) |

## Omics

### Metagenome / Microbiome

| 이름 | 구분 | 설명 |
|---|---|---|
| [clinical-microbiome-agents-md](https://github.com/KitHubb/clinical-microbiome-agents-md) | 내 스킬 | 임상 마이크로바이옴 R 분석(phyloseq, tidyverse)용 AGENTS.md 하네스입니다. |

### Transcriptome

| 이름 | 구분 | 설명 |
|---|---|---|
| [clinical-bulk-RNA-agents-md](https://github.com/KitHubb/clinical-bulk-RNA-agents-md) | 내 스킬 | 임상 bulk RNA-seq downstream 분석(GSEA, ORA, 네트워크 등)용 AGENTS.md 하네스입니다. |

## 자동화

| 이름 | 구분 | 설명 |
|---|---|---|
| [agent_for_nextflow](https://github.com/KitHubb/agent_for_nextflow) | 내 스킬 | 연구실 Nextflow DSL2 파이프라인 구축 및 유지보수용 Codex AGENTS.md 가이드입니다. |

## 기타

준비 중입니다.

## 라이선스

외부 스킬의 저작권과 라이선스는 각 원저작자에게 있습니다. 이 저장소에는 외부 스킬 원문을 복사하지 않습니다.
