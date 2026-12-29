# dial0

[dial0](https://dial0.chat) is a customer support service for chat, phone and AI answers. This plugin connects Claude to your dial0 workspaces, so you can ask how support is going and edit your help center pages in a conversation.

You need a dial0 account with the owner or admin role. Create one at [app.dial0.chat](https://app.dial0.chat/signup).

## Connect

1. Add the plugin.
2. Connect the `dial0` server. In Claude Code, run `/mcp`, select `dial0` and authenticate. On claude.ai and in Cowork, use the plugin's **Connectors** tab.
3. In the browser, log in to dial0, choose one or more workspaces and the permissions to allow, then select **Allow**.

If you connect several workspaces, name the one you mean in your question. To add a workspace later, disconnect and connect again.

A connection lasts 90 days. To end it sooner, revoke it under **Settings › API keys** in each dial0 workspace.

## Try it

- "Compare last week's new conversations and first reply time with the week before."
- "Which hours had the most missed calls this month?"
- "How many conversations did AI resolve on its own in the last 30 days?"
- "Make the help center home page background navy and give me the preview link."

## What's included

| Part | What it does |
|---|---|
| `support-report` skill | Reports on conversations, first reply time, ratings, AI resolution and calls |
| `edit-help-center` skill | Edits help center pages as a draft, shows a preview, and publishes when you ask |
| `dial0` MCP server | `https://app.dial0.chat/api/mcp`, the tools both skills use |

## Data

The plugin has no code that runs on your computer and stores nothing itself. Claude sends requests to the dial0 workspaces you connected through `app.dial0.chat`:

- **Reports**: the dates you ask about. dial0 returns totals only, without message text, phone numbers, customers or individual agents.
- **Help center**: the page HTML that Claude reads and saves, and the list of published versions with the name of the person or API key that published each one. Edits stay in a draft until you ask Claude to publish them, and published versions can be restored.

You choose which of the two permissions to allow when you connect. See the [privacy policy](https://dial0.chat/privacy.html) and [terms](https://dial0.chat/terms.html).

## Help

Read the [MCP guide](https://developers.dial0.chat/mcp), visit the [help center](https://help.dial0.chat), or write to support@dial0.chat.

## License

[MIT](LICENSE). The license doesn't cover the dial0 name or logo (`icon.png`).

---

## 한국어

dial0의 상담과 전화 통계를 묻고 고객센터 페이지를 고칠 수 있는 플러그인입니다. dial0의 소유자나 관리자 계정이 필요합니다.

1. 플러그인을 추가합니다.
2. `dial0` 서버를 연결합니다. Claude Code에서는 `/mcp`에서 `dial0`을 고르고 인증합니다. claude.ai와 Cowork에서는 플러그인의 **커넥터** 탭에서 연결합니다.
3. 브라우저에서 dial0에 로그인하고 회사와 권한을 고른 뒤 **허용**을 누릅니다. 회사는 여러 개를 고를 수 있습니다.

이렇게 물어보세요.

- "지난주 상담을 그 전주와 비교해줘"
- "이번 달에 부재중 전화가 많은 시간대는 언제야?"
- "고객센터 첫 화면 배경을 남색으로 바꾸고 미리보기 링크를 줘"

여러 회사를 연결했으면 질문에 회사 이름을 적으세요. 나중에 회사를 더하려면 연결을 끊고 다시 연결하세요.

연결은 90일 동안 유지되고, 회사마다 dial0의 **설정 › API 키**에서 언제든 끊을 수 있습니다.
