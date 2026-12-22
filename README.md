# Freebie Delivery Check

A signup page can work perfectly while its delivery email points to last month's guide. This n8n workflow helps creators check the path from a signup to a promised download using a test inbox they control.

## Workflow screenshot

![Original Arabic workflow in the n8n editor](1.jpg)

> **Note:** The screenshot shows the original Arabic workflow. The downloadable workflow is fully translated into English.

## How it works

1. A creator completes one manual signup with fictional details and records the time.
2. An authenticated n8n form collects the test details. Invalid inputs return a correction list.
3. HTTP HEAD requests check the landing page, signup page and file URL. Each request has a 12-second timeout and allows up to five redirects.
4. Gmail searches for messages sent to the test address after signup with the expected subject phrase. Only a single match proceeds to message retrieval.
5. The workflow checks the recipient, subject and links in the decoded message. An English report lists URL responses and follow-up actions.

The workflow sends no email and submits no external form. It cannot confirm that a form renders properly or that the downloaded file contains the intended material.

## Setup

1. Import [workflow.json](workflow.json) into an n8n instance with authenticated forms, Code nodes and HTTP Request nodes.
2. Configure a Gmail OAuth2 credential for a dedicated test inbox. The connection must allow searching messages and reading their content.
3. Select the same credential in **Search Gmail** and **Read Delivery Email**. Keep the other HTTP nodes unauthenticated.
4. Keep n8n user authentication and execution permissions enabled. Leave the workflow unpublished for manual testing.
5. Use only approved public destinations. Review [the security notes](SECURITY.md) before connecting a mailbox.

No AI model, spreadsheet or external package is required.

## Run a check

Sign up through your own page first. Wait for the usual delivery interval, then open **Delivery Check Form** in test mode. Replace the illustrative values below with your own test data.

| Input | Example |
| --- | --- |
| Landing page | https://creator.example.com/free-guide |
| Signup page | https://creator.example.com/signup |
| Expected freebie | https://cdn.example.com/guide.pdf |
| Test inbox | owner@example.com |
| Subject phrase | Your free guide |
| Signup time | 2026-12-14T16:30:00+03:00 |

Use the actual signup time within the last seven days, including a UTC offset or Z. Repeat the landing URL if the form is embedded. Use a distinctive subject phrase of 3 to 120 characters.

## Read the report

| Result | What to do |
| --- | --- |
| passed | Open the message yourself and confirm the correct file displays. |
| manual_review | Inspect redirects, unsupported HEAD responses, HTML previews or tracking links in a browser. |
| needs_attention | Check the reported page, mailbox connection or delivery mismatch before testing again. |

For example, a link to **/old-guide.pdf** fails the check for **/guide.pdf** even if the file server responds successfully. The comparison uses origin and normalized path. Query parameters and fragments do not establish file identity. Verify signed links and version parameters manually.

If several messages match, narrow the time window or use a more specific subject phrase. If none match, check the inbox and delivery delay before repeating the signup.

## Validation

Local checks use simulated HTTP responses and Gmail messages. Live Gmail access and delivery through a real signup page still require verification after import.

[Project summary](PROJECT_SUMMARY.md) · [MIT license](LICENSE)
