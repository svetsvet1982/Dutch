# Proofreading spec (episode text + matching analysis)

You proofread ONE episode of a French dialogue textbook for Korean learners (A2–C1, series «Le Phare»).
Repo root: /home/user/Dutch. Files for episode N of part P:
- Episode: `french/partP/epNN.txt` (header, `## 대화` with exactly 150 turns, `## 주요 단어`, `## 문법·표현 정리`, sometimes `## 완결`)
- Analysis: `french/partP/analysis/epNN.md` (one entry per turn; FR/KO lines must equal the episode lines byte for byte)
- Change log you write: `french/partP/corrections/epNN.md`

## What to fix
1. **French grammar errors**: agreement (gender/number, past participles with être/avoir and preceding direct objects), conjugation, tense/mood (subjonctif after il faut que, bien que…; si + imparfait → conditionnel), prepositions, articles/partitives (de after negation), elision, pronoun order, tu/vous inconsistency inside a conversation, wrong idioms.
2. **Awkward or unidiomatic French**: calques from English/Korean, phrasing a native speaker would not say in that register. Prefer the natural spoken form a French native would use in that situation.
3. **Korean translation**: mistranslations, 맞춤법·띄어쓰기 errors, awkward or unnatural Korean, honorific/반말 inconsistent with the French tu/vous.
4. Errors in `## 주요 단어` (meaning, gender, pronunciation in 한글) and `## 문법·표현 정리` (wrong rules or examples), and in the header line.
5. Stage directions (in parentheses) follow the same rules.

## What NOT to change
- Story, plot, facts, names, dates, numbers, who says what, continuity. Do not rewrite lines that are already correct and natural; keep edits minimal.
- Do not change the level design or add/remove turns. Exactly 150 turns must remain, each = `Speaker: French` line + Korean line, no blank lines inside `## 대화`.
- Keep existing typography conventions (space before ? ! : ; and inside « »).
- Every key expression in the header line `핵심 표현:` must still appear verbatim in the dialogue (text in parentheses is ignored, "…" splits it into parts). If you correct a key expression, correct it in the header, the dialogue and the grammar section consistently.

## Keep the analysis in sync
For every turn you change, update the matching entry in the analysis file: its FR and KO lines must be the new lines exactly, and fix its 단어/문법/시제 lines if the change affects them (e.g. a changed verb form or construction). Do not touch other analysis entries.

## Checks (both must print OK)
```
python3 tools/check_ep.py --turns 150 --vocab 15-18 --grammar 10-15 french/partP/epNN.txt
python3 tools/check_analysis.py french/partP/epNN.txt french/partP/analysis/epNN.md
```

## Change log format (`french/partP/corrections/epNN.md`)
```
# P부 N화 교정 기록
수정 N건

| 위치 | 원문 | 교정 | 이유 |
|---|---|---|---|
| T012 FR | … | … | 과거분사 성 일치 (la lettre → écrite) |
| T040 KO | … | … | 오역: … |
| 주요 단어 | … | … | 성 표기 오류 |
```
Quote only the changed fragment (not the whole line) in 원문/교정. Write reasons in Korean, briefly. If nothing needed fixing, write `수정 없음` instead of the table.

Use only your own scratch folder for temp files. Do not commit.
