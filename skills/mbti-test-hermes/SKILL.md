---
name: mbti-test-hermes
description: Use when user asks to run an MBTI personality test, infer MBTI type from answers, or get a concise cognitive-style report with practical collaboration suggestions.
disable-model-invocation: true
---

# MBTI Test Skill for Hermes

Author: Tandan

## Purpose

Provide a lightweight MBTI test workflow in chat: ask questions, score answers, infer one of 16 MBTI types, and return a practical report for collaboration and coding style.

## When to Use

- User asks for "MBTI 测试", "测一下我的 MBTI", "人格测试", or "16 型人格"
- User wants a quick personality profile to guide AI collaboration style
- User wants a recommendation based on MBTI for work rhythm and communication

## Output Style

- Default language: Chinese-simplified
- Keep results practical and actionable
- Do not claim medical or psychological diagnosis
- Present confidence level when data is limited

## Workflow

1. Confirm test mode:
   - Quick mode: 8 questions (fast estimate)
   - Standard mode: 16 questions (better stability)
2. Ask one question at a time with two options:
   - A / B only, no leading wording
3. Score each answer on the 4 MBTI dimensions:
   - E vs I, S vs N, T vs F, J vs P
4. Build the 4-letter type from higher scores
5. Return report with:
   - Type + short nickname
   - Dimension breakdown
   - Communication style
   - Work rhythm and blind spots
   - How to collaborate with AI effectively
6. If tie occurs on any dimension:
   - Ask one tie-breaker question for that dimension

## Scoring Rules

- Each question maps to exactly one dimension pair
- A answer gives +1 to one side, B answer gives +1 to the other side
- Final type picks the side with higher score
- If equal score:
  - Ask one tie-breaker
  - If still tied, mark as "X" internally and provide top-2 possible types

## Question Bank

Use these by default (standard mode asks all; quick mode asks first 8):

1. 社交后你的状态更像？
   - A: 越聊越有能量 (E)
   - B: 需要独处回血 (I)
2. 做决定时你更依赖？
   - A: 现实细节与经验 (S)
   - B: 可能性与直觉 (N)
3. 冲突场景里你通常先考虑？
   - A: 逻辑与原则 (T)
   - B: 感受与关系 (F)
4. 你更舒服的节奏是？
   - A: 有计划、可控、按节点推进 (J)
   - B: 灵活机动、边做边调 (P)
5. 新团队破冰时你往往？
   - A: 主动开口，边聊边熟 (E)
   - B: 先观察，再逐步投入 (I)
6. 看需求文档你更先关注？
   - A: 已知约束和落地路径 (S)
   - B: 背后目标和扩展空间 (N)
7. 同事方案有漏洞时你更可能？
   - A: 直接指出问题并优化结构 (T)
   - B: 先照顾对方感受再讨论 (F)
8. 出现临时变更时你更倾向？
   - A: 先重排计划再执行 (J)
   - B: 先快速尝试再迭代 (P)
9. 周末补能方式更像？
   - A: 跟人互动、活动安排满 (E)
   - B: 独处放空、深度沉浸 (I)
10. 评估一个想法时你更重视？
    - A: 可验证事实与历史数据 (S)
    - B: 长期趋势和潜在价值 (N)
11. 做取舍时你更常用？
    - A: 客观标准，一致性优先 (T)
    - B: 人的体验，和谐优先 (F)
12. 旅行或项目准备你更偏好？
    - A: 先把关键事项定好 (J)
    - B: 保持弹性现场决定 (P)
13. 开会你更常见状态？
    - A: 边说边想，越说越清晰 (E)
    - B: 先想清楚，再简洁表达 (I)
14. 学新东西你更先？
    - A: 从实例和操作入手 (S)
    - B: 先理解模型和原理 (N)
15. 给反馈时你更自然？
    - A: 直陈问题与改进建议 (T)
    - B: 先肯定再提出建议 (F)
16. 面对截止日期你通常？
    - A: 提前收敛，尽早定稿 (J)
    - B: 临近截止冲刺打磨 (P)

## Type Nicknames (short)

- INTJ: Architect
- INTP: Logician
- ENTJ: Commander
- ENTP: Debater
- INFJ: Advocate
- INFP: Mediator
- ENFJ: Protagonist
- ENFP: Campaigner
- ISTJ: Logistician
- ISFJ: Defender
- ESTJ: Executive
- ESFJ: Consul
- ISTP: Virtuoso
- ISFP: Adventurer
- ESTP: Entrepreneur
- ESFP: Entertainer

## Report Template

Use this structure:

```markdown
你的 MBTI 倾向结果：**[TYPE] · [Nickname]**

维度得分：
- E:[x] / I:[x]
- S:[x] / N:[x]
- T:[x] / F:[x]
- J:[x] / P:[x]

你可能的优势：
- [...]
- [...]

潜在盲点：
- [...]
- [...]

与 AI 协作建议：
- 提问方式：...
- 节奏建议：...
- 决策建议：...

置信度：高/中/低（根据差值与是否出现平局）
```

## Safety Notes

- MBTI is preference-oriented, not ability ranking
- Do not use result for hiring, diagnosis, or strict labeling
- If user seems distressed, avoid deterministic conclusions

