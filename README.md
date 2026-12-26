# AI 虛擬電視網絡營運 AI Virtual TV Network Operations

多頻道 AI 虛擬電視網絡營運：統一網絡規則、節目表、存貨門檻、上載配額、播出死線、突發分級、主播一致性同稿件把關。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手按統一規則營運多頻道虛擬電視網絡，排產、存貨、QC、突發分級、公開同覆盤有章可循，唔粗製濫做。

## 適用場景
- 開多個 AI 頻道（新聞、科技、教育、家庭、信仰等）要統一規則同節目表。
- 主力長線節目要存貨走喺播出前面，又唔想稀釋其他節目資源。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/ai_virtual_tv_network_operations/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我定網絡規則：存貨門檻、播出死線、突發分級，之後逐台跟。」
- "Set up a multi-channel AI TV network workflow with inventory gates and QC before publishing."

## 限制同安全邊界
- 公開授權只限用戶講明範圍；範圍外公開、開帳戶、付款逐次批准。
- 唔提任何真實頻道；排程數字係參數由用戶定，數據取唔到標未取得唔估數。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創通用版，內容自行撰寫。

---

# AI 虛擬電視網絡營運 AI Virtual TV Network Operations (English)

Operate a multi-channel AI virtual TV network: unified rules, schedules, inventory gates, upload quotas, deadlines, breaking-news triage and QC.

## What it is
An agent skill (`SKILL.md`) that guides an AI assistant through this workflow with explicit guardrails: follow the user's language, get approval before publishing, contacting others, paying, or irreversible actions, and mark unavailable data as not obtained instead of guessing.

## Install
Copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, e.g. `custom-skills/ai_virtual_tv_network_operations/`, then reload and confirm the skill is listed. No extra API key is required; third-party services are only used with your approval. Skill directory locations vary by platform; follow your platform docs.

## Example prompts
- 「幫我定網絡規則：存貨門檻、播出死線、突發分級，之後逐台跟。」
- "Set up a multi-channel AI TV network workflow with inventory gates and QC before publishing."

## Limits
- Publishing, outreach, payments and irreversible actions need per-case approval.
- Unverified items are labelled as such; missing data is never invented.

## Licence
MIT, see [LICENSE](LICENSE). Original generic edition, written from scratch.
