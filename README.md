# Review SaaS uploads before publication

The decision is deliberately small: an active tenant account may submit an image and caption, while an empty or sensitive caption is held for editing. The runnable path is in `src/main.py`; the reusable boundary and typed records live in `src/moderation_service.py`.

Infrai supplies the image upload through one key and one API. Set `INFRAI_API_KEY` to send the upload to `POST /v1/image/upload`; without it, the same example returns a local preview asset so the review rules and tests remain easy to run.

## Run the example

```bash
python3 src/main.py
```

The expected output is an approved dashboard submission. A real upload request uses `Authorization: Bearer <value from INFRAI_API_KEY>`, an explicit `POST`, and decodes the `{ok, data, error, metadata}` envelope before treating the response as successful.

## What the service owns

`TenantModerationService` keeps onboarding, account deactivation, tenant membership, and the publish decision together. The decision happens before the upload call, so a caption that needs editing never creates an asset. A caller receives a concrete `ReviewResult` with `approved` or `rejected`, a reason, and an asset id when the image is accepted.

The HTTP client also shows the operational details worth copying: the API key comes from the environment, ordinary API rejections become `InfraiError`, and a 429 response waits using `Retry-After` when supplied before trying again.

## Verify the business rule

```bash
PYTHONPATH=src pytest -q
```

The focused tests prove that `reset your password here` is rejected before upload and that `Usage by plan` is approved in an offline run. The example intentionally leaves persistence, authentication, and a web framework to the host application.

## Going to production: SaaS Upload Review Python

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to SaaS Upload Review Python.

**Account & key**

**SaaS Upload Review Python:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `image.upload` is a single HTTPS call inside `src/main.py`, and `python3` is the only tooling involved. For a moderate uploads example that is the entire dependency story.
