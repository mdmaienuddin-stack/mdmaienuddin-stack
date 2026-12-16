# JARVIS & Nemo
**Two ways to build an assistant that asks before it acts**

![Illustrated assistant approval workflow](../media/assistants-walkthrough.png)

**JARVIS** is a self-hosted personal assistant prototype with a local agenda, tasks, notes, an optional local language model, and an approval screen before actions. A sample flow is to propose a task, review its date and time, approve it, then see it in the agenda.

**Nemo** is a separate native Android prototype. In demo mode, it can parse simple reminder requests and draft replies without a paid AI key. A sample flow is to enter a reminder, verify the time, and save it. Its draft handoff opens a compose window for the user to review; it does not send mail itself.

JARVIS's documented tests cover local workflows. Nemo's debug APK was built, but on-device speech, alarms, and account integrations were not independently verified. Live services and model options require separate setup.

[Back to the portfolio](../README.md)
