# Purchase Approval System

A purchase request app built with **Base44**, connected through **webhooks** to **n8n** workflows that classify requests with **Gemini**, route them by business rules, and notify people by email.

Portfolio project. All data is fictional.

![Manager approval screen](screenshots/manager-screen.png)

## The Problem

Purchase requests often arrive by email or chat, with missing details and no clear status. This system gives employees one form, gives managers one approval screen, and handles the simple cases automatically.

## How It Works

```mermaid
flowchart TD
    A[Employee submits a request in Base44] -->|POST webhook| B[Gemini: category and missing info]
    B --> C[Validate the model output]
    C --> D{Switch}
    D -->|Invalid or missing amount| E[needs_info]
    D -->|Details missing| F[needs_info + a question]
    D -->|AI failed| G[Email the manager]
    D -->|Up to 500 ILS| H[approved]
    D -->|Above 500 ILS| G
    G --> I[pending_manager]
    I --> J[Manager decides in Base44]
    J -->|POST webhook| K[Email with the decision]
```

Each webhook call returns `status`, `category` and `message`, and the app updates the request. An employee who gets `needs_info` can edit the request and send it again.

## Screenshots

**New request form**

![New request form](screenshots/new-request.png)

**The n8n workflow that handles a new request**

![n8n workflow](screenshots/request-workflow.png)

## Built With

| Tool | Used for |
|---|---|
| Base44 | Hebrew RTL app: request form, personal request list, manager screen, settings, sign-in and roles |
| n8n | Two workflows: new request, and manager decision |
| Google Gemini | Classifying requests and detecting missing information |
| Gmail | Notifications |
| Postman | Testing the webhooks directly |

## Design Decisions

- **The model does not approve anything.** Gemini only returns a category, a missing-info flag and a question. Amount limits are fixed rules in n8n.
- **Model output is validated.** Only known categories and a real boolean are accepted. Anything else is treated as a failure.
- **Failures go to a person.** If Gemini fails, the request goes to the manager and is not approved automatically.
- **Email failures do not block the process.** The Gmail step retries, then the workflow continues and the request still reaches the manager screen.
- **The amount is checked again in n8n.** A webhook can be called without going through the form.

## Test Cases

All cases were run manually, through the app or with Postman.

| Case | Expected result |
|---|---|
| Clear request, 100 ILS | `approved` |
| 500 ILS (limit) | `approved` |
| 501 ILS (just above the limit) | `pending_manager` |
| Clear request, 1200 ILS | `pending_manager` and an email to the manager |
| Amount 0, negative or missing | `needs_info` |
| Vague request | `needs_info` with a question |
| Software request without a product name | `needs_info`, then edit and resubmit |
| Invalid Gemini model name | `pending_manager`, category "not classified" |
| Manager approves with a note / rejects | Email with the decision |
| Unknown decision value | HTTP 400, no email |
| Signed in as a non-admin user | No access to the manager and settings screens |

## Known Limitations

- The webhooks are called from the browser, so their URLs are visible to users. CORS is limited to the app's origin, but CORS does not stop direct calls. A real deployment should call them from a backend with a secret.
- Emails go to one fixed address. Accepting a recipient from a public webhook would let anyone send mail from the account.
- Retrying a request can send the manager a second email, because repeated request IDs are not filtered yet.

## Running It

1. Import both files from `workflows/` into n8n.
2. Add your own Gemini and Gmail credentials, and replace `your-email@example.com` in the Gmail nodes.
3. Replace `https://YOUR-APP.base44.app` with your app's address, in **Allowed Origins (CORS)** of both Webhook nodes and in the manager email. Do not add a trailing `/`.
4. Publish both workflows.
5. Paste the two production webhook URLs into the app's Settings screen.
