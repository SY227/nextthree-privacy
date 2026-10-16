# NextThree Privacy Policy

**Last updated:** October 15, 2026

NextThree (“NextThree,” “we,” “us”) is a local-first productivity app developed by FoxForge Studio. It helps you turn one task into three smaller actions, save your progress, return to unfinished work, optionally use Google Gemini for AI-generated plans and revisions, or use a simple on-device starter without AI.

This Privacy Policy explains what information NextThree processes, where it is stored, when information is sent to third parties, and what choices you have.

---

## Summary

- NextThree does not require a NextThree account or login.
- Your task sessions, actions, progress, timers, settings, drafts, and free-plan balance are stored locally on your device.
- You can delete individual saved task sessions from Recent.
- Google AI is optional.
- Before an AI request is made, NextThree asks for permission to send your task and relevant progress to Google Gemini through Firebase AI Logic.
- You can withdraw AI permission in Settings.
- Withdrawing AI permission stops future NextThree AI requests until you agree again. It cannot recall information already transmitted.
- NextThree also provides an on-device starter that does not send your task to Gemini.
- NextThree uses Firebase App Check with Apple App Attest or DeviceCheck to help protect AI requests.
- NextThree offers an optional one-time Unlimited purchase through Apple StoreKit. It is not a subscription.
- NextThree does not use advertising or cross-app advertising tracking.
- The current release does not include a third-party analytics or crash-reporting SDK.
- NextThree does not operate a developer-hosted user database containing your saved task history.

---

# Information stored locally

## 1) Task draft

Text you enter on the Home screen may be stored locally as an unfinished draft so it can remain available if you leave and return to the app.

The draft is stored using Apple's local application preferences.

Submitting a draft to Google Gemini occurs only when you request an AI plan and AI permission has been granted.

---

## 2) Saved task sessions

When a plan is successfully created or you choose an on-device starter, NextThree saves the task session locally.

A saved session may include:

- the original task text;
- whether you selected a smaller or “tiny” plan;
- generated or local starter actions;
- action titles;
- action hints;
- estimated action duration;
- completion criteria;
- whether an action is pending, completed, or skipped;
- completion dates;
- previous versions of edited or revised actions;
- plan source, such as Gemini or the on-device starter;
- session status;
- creation and update dates;
- task/session identifiers;
- focus state;
- locally stored timer state; and
- information needed to resume the task.

Saved task sessions are stored in NextThree's private local application storage.

---

## 3) Progress and completion history

NextThree stores your progress so that you can pause and continue later.

Progress may include:

- completed actions;
- skipped actions;
- unfinished actions;
- action completion timestamps;
- current action;
- focused action;
- paused or active state;
- finished-task status; and
- changes you manually made to actions.

An action is considered completed only when you mark it completed.

Starting or finishing a timer does not itself mark an action completed.

---

## 4) Local timer information

When you use an action timer, NextThree may save information such as:

- the applicable action identifier;
- time remaining;
- whether the timer is currently running; and
- the time at which a running timer started.

This information remains part of the locally saved task session.

---

## 5) Free-plan usage

NextThree currently provides a limited number of free AI task plans before the optional Unlimited purchase is required for additional new AI plans.

The current release begins with **10 free task plans**.

NextThree stores locally:

- the number of free plans remaining; and
- identifiers needed to prevent the same successfully saved session from being charged more than once.

A free task is charged only after a valid plan is successfully saved.

Failed, cancelled, clarification-only, or unsaved requests do not intentionally consume a free plan.

The on-device starter does not consume a free AI task.

---

## 6) Preferences

NextThree stores local preferences including:

- appearance preference;
- haptic-feedback preference; and
- AI-permission status.

These settings are stored on your device.

---

# Google AI

## 7) Explicit AI permission

Google AI is optional.

Before NextThree sends a task to Google Gemini, the app checks whether you have granted AI permission.

If permission has not been granted, NextThree presents a disclosure explaining that your task and relevant progress will be sent to Google's Gemini service through Firebase AI Logic.

An AI request is not made merely because this disclosure is displayed.

The request proceeds only after you choose to continue with AI.

---

## 8) Withdrawing AI permission

You can withdraw AI permission in Settings.

Withdrawing permission prevents future NextThree AI requests until you grant permission again.

Your locally saved sessions remain available after AI permission is withdrawn.

Withdrawing permission does not retract or delete information that was already transmitted to Google during an earlier AI request.

---

## 9) Initial AI task generation

When you request AI-generated steps, NextThree may send Google Gemini information including:

- your task text;
- whether you requested a smaller/tiny plan;
- relevant completed actions;
- relevant skipped actions;
- relevant unfinished actions;
- clarification information, if applicable; and
- instructions necessary to generate the next three actions.

For a new task, the progress lists normally begin empty.

Gemini returns a structured response that may contain:

- three proposed actions;
- action titles;
- hints;
- estimated durations;
- completion criteria;
- a clarification question; or
- a suggestion that no additional plan is needed.

NextThree validates AI output before saving a plan.

---

## 10) Clarification answers

Sometimes Gemini may return one clarification question before producing a plan.

If you choose to answer it, the clarification text you enter is added to the task context and may be sent to Gemini in the next request.

A clarification answer is limited by the app before submission.

The clarification step by itself does not intentionally consume a free task plan.

---

## 11) Continuing a task with another three actions

After resolving a set of three actions, you may request another three.

For this request, NextThree may send relevant saved progress including:

- the original task;
- completed action titles;
- skipped action titles;
- unfinished action titles; and
- other context necessary to generate the continuation.

This allows Gemini to avoid treating unfinished or skipped work as completed work.

---

## 12) Making an action smaller or changing its approach

If you ask NextThree to make a current action smaller or suggest a different approach, a new AI request may be made.

That request can include:

- the original task;
- relevant completed, skipped, and unfinished progress;
- the current three action drafts;
- the action you selected;
- which other actions must remain unchanged; and
- whether you requested less time or a different approach.

The AI-generated revision is previewed before it replaces the locally saved action.

NextThree validates that unrelated actions were not changed before applying the revision.

---

## 13) AI output and saved data

AI-generated steps that you accept become part of your locally saved task session.

NextThree does not operate its own remote database for storing your task-session history.

Information already transmitted to Google may be processed or retained under Google's applicable service terms even if you later delete the local session.

---

# On-device starter

## 14) Local starter

NextThree provides a simple starter plan that can be generated entirely on the device.

Using the on-device starter:

- does not send the task to Gemini;
- does not require Google AI;
- does not use a free AI task plan; and
- saves the resulting starter session locally.

If a session originated from the on-device starter, AI revision features may remain unavailable unless you later start an AI-enabled task with appropriate access.

---

# Google, Firebase AI Logic, and retention

## 15) Firebase AI Logic

NextThree uses Firebase AI Logic to access Google's Gemini Developer API for optional AI features.

The current release is configured to use a Gemini model for generating or revising task plans.

Firebase currently states that Firebase AI Logic itself does not store customer model input and output data.

However, the selected Gemini provider's own processing and retention rules still apply.

Google's service behavior can also depend on project configuration, billing tier, monitoring, logging, or other settings controlled outside the app.

For that reason, NextThree does not claim that all AI requests have one fixed provider-side retention period.

If Google or Firebase logging or monitoring is enabled for the developer project, prompts, responses, request metadata, or related service information may be processed or retained according to Google's applicable settings and terms.

NextThree does not itself use your task text to train a separate FoxForge Studio AI model.

---

## 16) Information you should avoid sending

AI requests can contain the task text you write and relevant progress associated with that task.

Do not enter passwords, complete payment-card numbers, authentication secrets, or other information that you do not want transmitted to the AI service.

AI suggestions may be incorrect or inappropriate for your situation.

You remain responsible for deciding whether to use, edit, skip, or complete an AI-generated action.

---

# Firebase App Check

## 17) App integrity verification

NextThree uses Firebase App Check to help protect Firebase-connected AI requests against unauthorized clients.

Production builds use:

- Apple App Attest when supported; or
- Apple DeviceCheck as a fallback when App Attest is unavailable.

These services may process technical information required to attest that a request comes from a legitimate app or supported device.

This can include attestation material and App Check tokens.

Firebase currently states that App Check does not retain attestation material itself. App Check tokens are subject to Firebase's token and security-retention practices.

NextThree does not use App Check information to profile the content of your tasks.

---

# Apple StoreKit and Unlimited

## 18) Optional one-time purchase

NextThree offers an optional product called Unlimited through Apple StoreKit.

The current product is a **non-consumable one-time purchase**.

It is **not a subscription**.

The app may communicate with Apple's App Store services to:

- load the available purchase product and price;
- determine whether Unlimited has already been purchased;
- receive transaction updates;
- process a purchase;
- verify the applicable entitlement; and
- restore an existing purchase.

Apple processes Apple Account and payment-related information needed to complete or restore purchases.

NextThree does not receive your full payment-card details.

The local free-plan balance and the Apple Unlimited entitlement are separate mechanisms.

---

## 19) Purchase restoration

You may choose **Restore Purchases**.

NextThree then requests Apple to synchronize applicable App Store purchase information and checks whether the Unlimited entitlement is available for the current Apple Account.

Purchase records are handled by Apple according to Apple's applicable policies.

---

# Data NextThree does not request during normal use

During normal use, the current release does not request access to:

- your contacts;
- precise location;
- approximate location;
- camera;
- photo library;
- microphone;
- Speech Recognition;
- health data; or
- advertising tracking permission.

NextThree does not require a user profile or NextThree account.

The current release does not use CloudKit to sync your task sessions.

---

# Advertising, tracking, and analytics

## 20) No advertising or tracking

NextThree does not display third-party advertising.

The current privacy manifest declares tracking as disabled.

NextThree does not use your task history for cross-app or cross-website advertising tracking.

---

## 21) Analytics

The current v8.6 release does not include Firebase Analytics, Firebase Crashlytics, or another third-party analytics/crash-reporting SDK in the app target.

NextThree does not operate a remote analytics database containing your raw task text.

Apple, Firebase, Google, or the App Store may independently process technical service information as part of providing their respective platforms and services.

---

# Local retention and deletion

## 22) Saved sessions

Saved sessions remain on your device until you delete them, delete the app, or they are otherwise removed through normal iOS storage behavior.

---

## 23) Deleting an individual session

You can open **Recent** and delete a saved task session.

Deleting a session removes NextThree's active local saved copy of that session.

Deleting the local session does not:

- retract information already transmitted to Gemini;
- delete provider-side information independently retained by Google; or
- alter App Store purchase records held by Apple.

---

## 24) Local draft and preferences

The current release does not provide a separate “delete all preferences” button.

Locally stored preferences and draft information remain in the app's local storage until changed, cleared through app behavior, removed with the app, or affected by normal device backup and restore behavior.

---

## 25) Deleting the app

Deleting NextThree removes data stored in the app's local container from the device, subject to normal iOS backup and restore behavior.

Deleting the app does not:

- retract prior Google AI requests;
- remove information independently retained by Google;
- remove App Store purchase history; or
- revoke a previously purchased non-consumable entitlement from the applicable Apple Account.

An eligible purchase may be restorable after reinstalling the app.

---

# Security

## 26) Local security

NextThree stores its session file in the app's private Application Support area.

On iOS, the app applies Apple's file-protection mechanism to the saved session file after it is written.

Local task sessions are not intentionally uploaded to a FoxForge Studio database.

---

## 27) AI request security

Firebase App Check is used to help verify AI requests from authentic copies of NextThree.

Network transmission to Google/Firebase is handled through the Firebase SDK and the security mechanisms provided by those services.

No storage or transmission system can be guaranteed to be completely secure.

---

# Support communications

Support communications are optional and separate from normal NextThree use.

NextThree does not automatically attach your task sessions or task history to a support message.

If you email **support@foxforgestudio.ai**, FoxForge Studio receives the information you voluntarily provide, which may include:

- your email address;
- your name, if you include it;
- the subject of your message;
- message content;
- message timestamps;
- attachments you deliberately send; and
- task or technical information you choose to describe.

Support communications are used to respond to your request, troubleshoot reported issues, investigate bugs, maintain reasonable support history, prevent abuse, and meet applicable legal obligations.

The **support@foxforgestudio.ai** mailbox is hosted through **Google Workspace / Gmail, provided by Google LLC**.

Support messages may be retained while a support request is open and for a reasonable period afterward when needed for support, security, abuse prevention, or legal purposes.

FoxForge Studio does not currently promise a fixed automatic deletion period for support communications.

You may request deletion of support communications that you previously sent by emailing **support@foxforgestudio.ai** and providing enough information to identify the conversation.

Where reasonably possible, the identified support communication will be deleted from active support records, subject to legal, security, fraud-prevention, backup, and provider-retention requirements.

---

# Privacy-policy hosting

This Privacy Policy is hosted using **GitHub Pages, operated by GitHub, Inc.**

Visiting this privacy-policy webpage is separate from using the NextThree app.

GitHub states that GitHub Pages logs visitors' IP addresses for security purposes.

NextThree does not send your saved task sessions, draft, progress, or free-plan balance to GitHub Pages.

---

# Same or equal protection

Google/Firebase process information for the optional AI and app-integrity functionality described above.

Apple processes information required to provide StoreKit purchasing, App Attest, DeviceCheck, and the App Store.

Google Workspace / Gmail processes information that you voluntarily send to FoxForge Studio support.

Any third party that processes user data for NextThree or NextThree support **provides the same or equal protection of user data** as stated in this policy and as required by Apple's App Review Guidelines.

---

# Your choices

You can:

- use the on-device starter instead of Google AI;
- decline AI permission;
- withdraw AI permission in Settings;
- grant AI permission again later;
- edit AI-generated actions;
- skip actions;
- undo completion;
- choose whether to accept an AI revision;
- pause and resume saved sessions;
- delete individual task sessions from Recent;
- choose whether to purchase Unlimited;
- restore a previous App Store purchase; and
- delete the app to remove data from the active local app container.

Withdrawing AI permission affects future requests only. It does not recall information already sent to Google.

Deleting a local session affects NextThree's local copy only. It does not retract earlier AI requests.

---

# Children’s privacy

NextThree is not directed to children under 13.

We do not knowingly collect personal information from children under 13 through a FoxForge Studio user-account service because NextThree does not operate such an account system.

---

# Changes to this policy

We may update this Privacy Policy if NextThree's features, providers, or data practices change.

The **Last updated** date above reflects the latest version.

---

# Contact

For privacy questions regarding NextThree, contact:

**FoxForge Studio**

**Email:** support@foxforgestudio.ai
