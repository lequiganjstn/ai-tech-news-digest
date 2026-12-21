# AI Tech News Digest

An automated daily email that summarizes tech news. Personal project.

## Problem
Checking and reading news articles every morning takes time. This workflow sends five short summaries with links to my inbox.

## How it works
1. **Schedule Trigger** runs daily (Asia/Manila time)
2. **RSS Read** fetches the BBC Technology feed
3. **Limit** keeps 5 articles
4. **Code** combines them into one block of text, so only one AI request is needed
5. **Google Gemini** writes a one-sentence summary of each
6. **Send Email** delivers the digest through Gmail SMTP

## Tools
n8n (self-hosted with Docker), Gemini API, JavaScript, Gmail SMTP

## Setup
1. Import the workflow JSON file into n8n.
2. Add your own Gemini API key credential.
3. Add an SMTP credential (`smtp.gmail.com`, port 465, SSL/TLS) using a Gmail app password.
4. Set the sender and recipient email addresses.
5. Set your time zone and schedule, then publish.

## Limitations
- The computer, Docker and n8n must be running at the scheduled time.
- Summaries are based only on the short RSS descriptions, not the full articles.
- AI summaries can contain mistakes, so check the linked article.
- Free API limits may change.
