---
name: signup-163-wechat-miniapp
description: Automate the combined 163 email signup and WeChat Mini Program signup flow in Chrome MCP, including mailbox login, email verification retrieval, current-page state detection, and resume-after-handoff behavior. Use when a user wants end-to-end browser automation for registering a new 163 mailbox, using that mailbox to register a WeChat Mini Program account, or resuming the flow after the user manually completes SMS verification, drag/image captcha, QR scan, or identity verification.
---

# 163 Email + WeChat Mini Program Signup

Drive the full browser flow with Chrome MCP. Read email verification codes directly from the 163 inbox when possible. Stop only for steps that require a human to solve or approve.

## Core Rules

- Reuse the current Chrome session. Do not switch to another profile or browser unless the user explicitly asks.
- Resume from the furthest completed step. Inspect the current page URL and visible text before restarting any flow.
- Use only user-provided data for mailbox local-part, password, phone number, Mini Program name, avatar, and introduction.
- Do not silently modify credentials. If 163 password rules reject the supplied password, or the requested mailbox name is unavailable, stop and ask the user for a replacement.
- Treat these as human handoff points: SMS codes, drag/image captchas, QR scan, real-name checks, subject verification, and any material upload that needs the user to choose or confirm documents.
- After a human handoff, take a fresh snapshot and continue from the current page instead of replaying the whole workflow.

## Workflow

### 1. Detect Current State

Check which page is already open and continue from there:

- `mail.163.com/register/...`: continue 163 registration
- `mail.163.com/js6/main.jsp...`: use the mailbox and retrieve codes
- `mp.weixin.qq.com/wxopen/waregister...`: continue WeChat account signup
- `mp.weixin.qq.com/wxopen/initprofile...`: continue Mini Program profile setup

If multiple relevant tabs exist, reuse the ones already logged in instead of opening duplicates.

### 2. Register the 163 Mailbox

Use `https://mail.163.com/register/index.htm`.

- If the user wants a custom mailbox local-part like `name@163.com`, switch from phone-number fast registration to `普通注册`.
- Fill mailbox local-part, password, and phone number.
- Tick the service-agreement checkbox.
- Submit and inspect the next step:
  - If 163 requests SMS verification, ask the user for the SMS code and continue.
  - If 163 reports mailbox name unavailable, stop and ask for a new mailbox name.
  - If registration succeeds, open the mailbox home page and keep that tab available for later email-code retrieval.

### 3. Keep the 163 Inbox Ready for Code Retrieval

Use the logged-in 163 mailbox tab as the verification-code source of truth.

- When a site sends an activation email, switch to the 163 inbox instead of asking the user to read it manually.
- Prefer the newest unread mail that matches the current flow, for example `微信小程序账号激活`.
- Open the message and extract the verification code from the mail body.
- If the inbox view looks stale, refresh or reopen the inbox and check the newest message again.

### 4. Register the WeChat Mini Program Account

Start from `https://mp.weixin.qq.com/`.

- Click `立即注册`.
- Choose `小程序`.
- Enter the 163 mailbox address as the login email.
- Use the requested Mini Program account password. If the user says it should match the mailbox password, reuse the exact same password string.
- Trigger `激活邮箱`.

At this stage, stop only for human-required items:

- drag/image captcha
- QR scan
- SMS verification

Once the user says the verification is complete, return to the page, re-snapshot it, and continue.

### 5. Retrieve the WeChat Email Verification Code

After WeChat sends the activation email:

- Switch to the 163 mailbox tab.
- Find the newest `微信小程序账号激活` email.
- Extract the 6-digit code from the body.
- Return to the WeChat signup tab and fill the code.
- Submit the registration form and continue to the profile step.

### 6. Complete the Mini Program Profile Page

On `https://mp.weixin.qq.com/wxopen/initprofile?action=index...`:

- Fill the Mini Program name from the user.
- Fill short name, avatar, and description only if the user gave those inputs or explicitly asked to continue with them.
- If a field is optional and the user did not provide data, leave it blank rather than inventing content.

## Name Check Behavior

The Mini Program name check is triggered from the profile page by the front-end `setting/name*.js` bundle on input change.

The page uses one business endpoint for both duplicate-name and non-compliance checks:

- `POST /wxopen/initprofile?action=check_nickname`

Typical request fields:

- `token`
- `lang=zh_CN`
- `f=json`
- `nick_name`
- `qrcheck_ticket`

Interpret `check_nickname_resp.ret` instead of guessing from UI wording:

- `0`: name is available
- `1004`: duplicate with an existing platform name
- `65201`: cannot use this name
- `20` or `210047`: likely non-compliant; supporting materials may be required
- `210041`: invalid characters or reserved words such as `微信`
- `210046`: name in infringement-protection period
- `211003`: name in 2-day protection period

If the user asks why a name failed, inspect this network response directly.

## Human Handoff Format

When a manual step is required, send a short status update with:

- the site and page
- exactly what the user must do
- what you will do immediately after they finish

Good examples:

- `163 registration is waiting for the SMS code sent to 135xxxx. Send me the code and I will finish the mailbox signup.`
- `Tencent drag captcha is open on the Mini Program signup page. Complete the captcha, then tell me to continue and I will fetch the email code automatically.`

## Resume Rules After Manual Intervention

When the user says they already handled something manually:

- list the open pages if needed
- select the most relevant tab
- inspect the current URL and visible text
- continue from the current state instead of assuming the previous state

Common resume points:

- 163 registration page waiting for SMS code
- 163 mailbox inbox already logged in
- WeChat registration page waiting for email code
- `initprofile` page waiting for name, avatar, or description
