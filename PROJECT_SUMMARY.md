# Freebie Delivery Check

**Goal** — Find delivery problems before sharing a free resource with an audience.

~~~text
Manual signup by the creator
  → Internal test form
  → Validate URLs, address, subject and time
  → Check landing page, signup page and resource
  → Search the test inbox
      One match     → Read message and compare delivery details
      Other results → Report missing, ambiguous or failed search
  → Display findings for the creator
~~~

**Example** — A reader receives the right email, but the button still points to a retired guide. The report flags the missing expected link so the creator can inspect the email template.

**Tools** — n8n Forms, JavaScript, HTTP HEAD requests and the Gmail API through OAuth2.

**Scope** — The creator performs the signup and verifies the final download. The workflow provides a technical check between those steps.
