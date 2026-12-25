# GPT Bulk

Queue text prompts in a ChatGPT conversation and let them run in order while you work in another tab.

[Product website and download](https://gptbulk-extension.vercel.app) · [Privacy policy](https://gptbulk-extension.vercel.app/privacy)

Version 1.0.8 can observe ChatGPT’s Stop control before the sent message appears in the conversation. **Diagnostics** shows whether GPT Bulk saw Stop, confirmed the sent prompt, and started checking for a return to idle. Update the files in the same folder, select **Reload** in your browser’s extension manager, and then refresh ChatGPT. The saved queue remains available, including any prompt that needs review after an interrupted send.

## Install

| Browser | Extensions page |
| --- | --- |
| Chrome | chrome://extensions |
| Edge | edge://extensions |
| Brave | brave://extensions |
| Opera | opera:extensions |
| Vivaldi and other compatible desktop Chromium browsers | Open the browser’s extension manager |

Turn on **Developer mode**, choose **Load unpacked**, and select the folder you extracted (the folder containing `manifest.json`). Refresh any open ChatGPT tabs.

For a temporary Firefox installation, open **about:debugging**, choose **This Firefox**, click **Load Temporary Add-on**, and select **manifest.json**. Firefox removes temporary installations when it restarts. Safari and mobile browsers are outside this package’s supported scope.

## Use the queue

1. Open an existing conversation on **chatgpt.com**. In a new chat, send the first message manually to create the conversation.
2. Open **GPT Bulk** above the ChatGPT message box. Type or paste one prompt at a time and select **Add prompt**. Ctrl+Enter or Cmd+Enter also adds the prompt.
3. Select **Start**. Keep the conversation tab open. You can switch tabs while the queue runs.
4. If GPT Bulk pauses after an uncertain send, check the conversation. Use **Remove sent prompt** if the prompt appeared or **Keep for retry** if it did not. Check for leftover draft text before restarting.

If GPT Bulk cannot confirm that a reply finished, it offers **I checked: ChatGPT finished**. Use this only after confirming the reply is complete. It applies to the current reply. The extension checks the next reply separately.

Queues are stored locally by conversation. Use **Pause** to stop the queue from advancing. A reply already underway may finish. A reload or closed tab pauses processing. Chrome can suspend background tabs and a sleeping computer pauses execution. Prompts go through the ChatGPT website using your existing session and its usage limits. The extension uses no API key or external server.

## How sending works

GPT Bulk requires an idle composer and the latest assistant turn’s completion controls. Both must stay present for a short interval. Before clicking Send, it checks the conversation, reads back the whole draft, and verifies that the Send button is enabled. It waits for the matching new user message and that message’s completed assistant reply before moving on. It records a send attempt before clicking so it can ask you to resolve an interrupted send instead of replaying it automatically.

ChatGPT can change these controls. If the extension cannot recognize a completion or verify the prompt, it waits or pauses. It supports the English ChatGPT interface and text prompts with no attachments.

## Browser check

Install Playwright separately, run its Chromium installer, and run **node qa/browser.cjs**. Set **PLAYWRIGHT_MODULE** if Playwright is installed outside this folder. Set **BROWSER_EXE** to try an installed Chromium browser in a fresh profile. The check uses a simulated page, not a real account. Passing it does not verify that the extension works with the current live ChatGPT interface. It exercises a thinking gap, exact multiline text, duplicate runner protection, draft protection, and an interrupted send without sending live prompts.
