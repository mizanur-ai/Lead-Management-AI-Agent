<p align="center"><img src="banner.png" alt="Lead Management AI Agent" width="100%"></p>

# Lead Management AI Agent

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![Airtable](https://img.shields.io/badge/Airtable-18BFFF?style=flat-square&logo=airtable&logoColor=white) ![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white) ![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white)

An n8n workflow that takes a lead from a web form, checks the email address, saves it to Airtable, sends a personal thank-you email written by AI, and tells the team on Slack.

[বাংলায় পড়ুন](#bangla)

## Who it is for

Agencies, freelancers and small businesses that get enquiries through a form. People stop waiting for an answer, the team hears about each lead at once, and mistyped email addresses are kept apart instead of lost.

## How it works

```mermaid
flowchart LR
  A[Lead form] --> B{Email format OK?}
  B -- yes --> C[(Airtable: valid leads)]
  C --> D[AI agent writes email]
  D --> E[Gmail sends it]
  E --> F[Slack: new lead]
  B -- no --> G[(Airtable: invalid leads)]
  G --> H[Slack: warning]
```

1. The form asks for a name, an email address and an interest: Automation, Marketing or CRM.
2. An **If** node tests the email format. Good and bad leads go to separate Airtable tables, so nothing is lost.
3. For good leads, `gpt-4.1-mini` drafts a thank-you email in Bangla that fits the person's interest.
4. Gmail sends the email, and Slack gets the lead's details.

## Setup

1. In n8n, open **Workflows → Import from File** and choose [`workflow.json`](workflow.json).
2. Add your own credentials for OpenAI, Airtable, Gmail and Slack.
3. Create an Airtable base with two tables (valid and invalid leads), each with the fields `Name`, `EMAIL` and `INTEREST`, and select them in the two Airtable nodes.
4. Choose your Slack channel in both Slack nodes.
5. Activate the workflow and open the form URL.

---

<h2 id="bangla">বাংলায়</h2>

**কী কাজের জন্য:** ফর্মে কেউ যোগাযোগ করলে উত্তর দিতে দেরি হয়, অনেক সময় ভুলেও যাওয়া হয়। এই workflow সেই কাজটা নিজে করে। এজেন্সি, ফ্রিল্যান্সার বা ছোট ব্যবসার জন্য উপযোগী।

**কীভাবে কাজ করে:**

1. কাস্টমার ফর্মে নাম, ইমেইল আর আগ্রহের বিষয় লেখেন।
2. ইমেইলের গঠন ঠিক আছে কি না দেখা হয়। ঠিক আর ভুল, দুই ধরনের তথ্যই Airtable-এ আলাদা টেবিলে জমা থাকে।
3. ঠিক থাকলে AI কাস্টমারের আগ্রহ অনুযায়ী বাংলায় ধন্যবাদ ইমেইল লেখে, আর Gmail সেটা পাঠায়।
4. টিম Slack-এ সঙ্গে সঙ্গে খবর পায়।

**চালাতে লাগবে:** n8n, আর OpenAI, Airtable, Gmail ও Slack অ্যাকাউন্ট। ধাপগুলো উপরের [Setup](#setup) অংশে আছে।

---

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh · [mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)

If this project helps you, a ⭐ helps others find it. কাজে লাগলে একটা ⭐ দিতে পারো।
