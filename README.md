# heist-crew

一個 Claude Code 外掛程式，把「如何更有野心地使用前沿模型」整理成可直接執行的 skill。

核心想法：模型進步的速度在加快，你交給它的任務也要跟著變大。不要只叫模型把舊流程做快一點，要從三個維度把任務拉高。

## Skills

| Skill | 用途 |
| --- | --- |
| `heist` | 總指揮。依序套用高度、深度、廣度，把一個平凡請求改寫成有野心的任務，確認後再執行。 |
| `altitude` | 高度。往上問「為什麼」，找出目標背後的目標，選擇在哪一層執行，並列出模型對結果負責所需的存取、資料與環境。 |
| `depth` | 深度。不用「你是專家」角色扮演，改用五個技巧：專家工具與流程、挑戰既有認知、找出新知識、不合理的目標、外部裁判。 |
| `range` | 廣度。像搶劫電影開場一樣組團隊，請進公司裡沒有的領域，並把任務裡的名詞換成動詞。 |
| `build-for-future-models` | 審查 AI 產品或新創點子：是在填補模型目前的缺口，還是假設模型會大幅變強、專注在人這一側。 |

## 安裝

在 Claude Code 中執行：

```
/plugin marketplace add panyuti-ai/heist-crew
/plugin install heist-crew@heist-crew
```

## 使用

- 直接描述任務，Claude 會在適合時自動載入對應 skill。
- 或明確呼叫，例如：「用 heist 幫我重新想這個任務：更新下一季的 QBR 簡報」。

## 結構

```
.claude-plugin/
  plugin.json
  marketplace.json
skills/
  heist/SKILL.md
  altitude/SKILL.md
  depth/SKILL.md
  range/SKILL.md
  build-for-future-models/SKILL.md
```

## 授權

MIT
