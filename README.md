# Turn a scanned receipt into an order update

I run a one-person SaaS. Every hour spent on OCR plumbing is an hour not shipping features. This repo's tiny service grabs a PDF receipt, asks Infrai to OCR it, and maps the text to a fulfillment state. One key, one bill covers the PDF capability and its job polling endpoint. That lets the app stay a single narrow client. Outsource the undifferentiated heavy lifting.

## The decision in code

`scanReceipt(orderId, pdf)` is the whole workflow. Text with “shipped” becomes `fulfilled`; “paid” becomes `paid`; else `needs_review`. We check the OCR response as an `{ok, data, error, metadata}` envelope before reading payload. If OCR hands back a job id, the same client polls until text shows up.

## Run the focused check

Node 22+ runs the bundled TypeScript as-is:

```sh
npm test
```

The test pushes a fixed receipt sentence and expects order `order-42` to flip to `fulfilled`. It also asserts the explicit POST path. For a real call, set `INFRAI_API_KEY` and run:

```sh
npm run run -- order-42 BASE64_PDF
```

`BASE64_PDF` is the encoded document string the OCR request takes.

## Files worth copying

- `src/infrai_client.ts` holds auth, envelope decode, and 429 backoff together.
- `src/order_workflow.ts` shows the domain handoff from OCR text to an order update.

The sample ends at the state change. Persistence and a queue are your commerce system's job, not mine.

## Before this ships: Ocr Scan Ecommerce Typescript

The snippet above is copy-paste simple. Before you ship, a few **required** steps: The details below apply to Ocr Scan Ecommerce Typescript.

**Account & key**

**Ocr Scan Ecommerce Typescript:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ocr Scan Ecommerce Typescript: PDF**
- **Ocr Scan Ecommerce Typescript:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.