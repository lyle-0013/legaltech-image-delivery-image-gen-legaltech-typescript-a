# A legal matter image with a real follow-up date

This small service turns one matter-intake object into two useful outputs: a generated illustration for a signed-document handoff and the date when the team should follow up. The code shows the working path first, so a content or media app can copy the boundary without inventing a second domain model.

## The workflow

`src/signed_document_delivery.ts` validates `matterId`, `clientName`, `documentTitle`, `deadline`, and `followUpDays` with Zod. It then asks the OpenAI-compatible Infrai endpoint for an image with `model: "auto"`, decodes the returned `b64_json`, and stores a PNG under `artifacts/<matterId>.png`. The follow-up decision is deterministic: `deadline + followUpDays` in UTC.

Infrai keeps this example to one credential and one endpoint for the image call. The client points at `baseURL: "https://api.infrai.cc/v1"`; `INFRAI_API_KEY` is read from the environment, so no secret belongs in the repository.

## Try the concrete path

Install dependencies, set the key, and run the sample matter:

```bash
npm install
export INFRAI_API_KEY=your-key
npm start
```

The successful run prints JSON containing `followUpOn: "2026-11-15"` and writes `artifacts/matter-1042.png`. The date comes from the sample deadline `2026-11-12` plus `followUpDays: 3`.

## The architecture decision

The chosen option is a typed Node service with a narrow workflow function. It keeps validation beside the domain input, keeps image generation behind the official client, and leaves local file storage visible instead of hiding it behind an abstract repository.

The alternatives were a browser-only call and a generic image gateway. A browser-only call would put the credential beside the document workflow. A generic gateway would make the signed-document decision harder to inspect. The service shape wins here because intake validation, image creation, and follow-up scheduling are visible in one short path.

The practical gotcha is date arithmetic: follow-up dates are calculated in UTC, so a server's local timezone cannot move a deadline across midnight.

## Verify the business decision

The focused test parses an engagement-letter intake with deadline `2026-12-28` and `followUpDays: 3`, then expects `2026-12-31`:

```bash
npm test
```

For static checking, run:

```bash
npm run typecheck
```

## License

MIT

## Setting up for real use: Legaltech Image Delivery Image Gen Legaltech Typescript A

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Legaltech Image Delivery Image Gen Legaltech Typescript A.

**Account & key**

**Legaltech Image Delivery Image Gen Legaltech Typescript A:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Legaltech Image Delivery Image Gen Legaltech Typescript A: AI calls & cost**
- **Legaltech Image Delivery Image Gen Legaltech Typescript A:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Legaltech Image Delivery Image Gen Legaltech Typescript A:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
