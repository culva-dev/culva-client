# culva-client

Python client for Culva: the hosted memory plane, the OpenAI-compatible gateway,
and offline verification of the evidence handles a recall returns.

**Status**: pre-release. PyPI publishing waits on legal sign-off; install from a
checkout.

## Install

```bash
pip install .                         # client only: remember/recall/read/delete/status,
                                      # request receipts, gateway chat
pip install ".[evidence]"             # + Ed25519 evidence verification (cryptography)
pip install -e .                       # editable, for development
```

The only base runtime dependency is `httpx`. Install `culva-client[integrations]`
when using the official OpenAI or Anthropic drop-in helpers; those SDKs are
optional. `cryptography` is optional and needed only to verify an EdDSA handle.

## Memory plane

```python
from culva_client import CulvaMemoryClient, CulvaConfig

with CulvaMemoryClient(CulvaConfig(api_key="culva_live_...")) as culva:
    culva.remember(text="Ryan switched to lattes on 2026-09-15.",
                 idempotency_key="note-2026-09-20-a")
    result = culva.recall("what does Ryan drink?")
    print(result.answer, result.status)
    if result.supported:
        for span in culva.read([ref.read_token for ref in result.evidence]):
            print(span)
```

`AsyncCulvaMemoryClient` is the same surface with `await`. Both are context
managers. Failures raise `CulvaError` with a stable `category`; retryable ones
carry `retry_after`.

Edge windows apply before authentication: 120 requests a minute per client IP
on `/v2`, 60 on OAuth and 30 on recovery. A `429` carries `retry_after` and the
client waits it out before retrying.

`idempotency_key` is 8–128 characters. Deleting a source that is missing or
already purged is an answer, not an error: the result carries
`status: "not_found"` and the id in `not_found[]`, the same shape `read` and
`status` use, so a retry is safe. Revoking a key stops it at once,
and OAuth tokens obtained from it die with it.

## Owner control and hand-off

The same client also reaches the surfaces added in 2026-12:

```python
culva.lesson_propose(text="Confirm delivery dates before quoting.", applies_to="deals")
culva.lesson_review(source_id="lesson_...", action="promote", note="checked")
culva.session_commit(session_id="s-1", summary="Quote review.", turns=[{"role": "user", "text": "..."}])
culva.session_distill(summary_source_id="sess_...", max_lessons=3)
culva.skill_apply(source_id="skill_...", inputs={"owner": "Wang"})
culva.delegate_key(scopes=["recall", "memory:partition"], team_id="team_...", ttl_seconds=600)
```

Also available: `lesson_list`, `skill_list`, `skill_create`, `skill_publish`,
`team_list`, `team_create`, `team_add_member`, `team_add_partition`,
`agent_heartbeat`, `agent_list`, `artifact_add`, `case_timeline`, `usage`.
They need the matching key scopes (read, write, audit or usage).

The REST data plane has helpers for the endpoints the MCP tools do not cover:

```python
culva.list_sources(state="active")            # lifecycle state and capture origin
culva.edit_source("src-1", text="corrected")  # previous body stays a version
culva.feedback("src-1", useful=True)
culva.export_partition("deals")
culva.import_bundle(bundle)
culva.wipe_partition("deals")
culva.subscribe_events("https://hooks.example/culva", ["recall"])
```

`GET /v2/sources` reports `origin` (`proxy`, `ingest`, `mcp`). An existing but
empty partition answers `424 PARTITION_EMPTY`; `424 NO_READY_EVIDENCE` means
extraction is unfinished.

## Gateway (chat)

```python
from culva_client import CulvaClient

with CulvaClient("your-api-key", base_url="https://api.culva.dev") as client:
    session = client.session()
    print(session.send("Hello, remember my name is Alice."))
    print(session.send("What's my name?"))   # session history is automatic
```

Streaming, receipts (`client.list_receipts()`, `client.get_receipt(id)`) and the
typed error hierarchy (`AuthError`, `QuotaError`, `NotFoundError`,
`ServerError`, base `CulvaGatewayError`) are covered in `examples/`.

## Drop-in OpenAI / Anthropic clients

Install the optional integration dependencies:

```bash
pip install ".[integrations]"
```

OpenAI:

```python
from openai import OpenAI
from culva_client import patch_openai

client = patch_openai(
    OpenAI(api_key="sk-upstream"),
    api_key="culva_live_...",
    base_url="https://api.culva.dev",
)
reply = client.chat.completions.create(
    model="your-configured-model",
    messages=[{"role": "user", "content": "Hello"}],
)
```

Anthropic:

```python
from anthropic import Anthropic
from culva_client import patch_anthropic

client = patch_anthropic(
    Anthropic(api_key="sk-ant-upstream"),
    api_key="culva_live_...",
    base_url="https://api.culva.dev",
)
reply = client.messages.create(
    model="your-configured-model",
    max_tokens=256,
    messages=[{"role": "user", "content": "Hello"}],
)
```

The helpers update the official SDK's actual HTTP transport, not only public
attributes: requests go to Culva's `/v1/chat/completions` or `/v1/messages` and
use the Culva key. The upstream provider key is replaced for that client object;
keep it only when you need to construct the client before patching, and never
commit either credential.

An explicit Culva key is required whenever a helper changes `base_url`; the
helper will not silently forward an upstream credential to Culva. OpenAI URLs
are normalized idempotently, so both `https://api.culva.dev` and
`https://api.culva.dev/v1` are accepted.

For a one-line OpenAI client, set `CULVA_API_KEY` and `CULVA_GATEWAY_URL`, then call
`culva_client.auto()`. The helper validates environment variables before importing
the optional OpenAI dependency and gives an actionable install error.

## Verify an evidence handle offline

```python
import requests
from culva_client import verify_evidence_token

keys = {
    key["kid"]: key["x"]
    for key in requests.get(
        "https://api.culva.dev/.well-known/spm-evidence-keys.json", timeout=10
    ).json()["keys"]
}
verified = verify_evidence_token(ref.read_token, public_keys=keys)
assert verified.source_id == ref.source_id
```

Verification needs no credential and no call back to the server that minted the
handle. See [Evidence verification](https://docs.culva.dev/python-sdk#verification)
for what it does and does not prove.

## Two error bases

`CulvaError` (memory plane) and `CulvaGatewayError` (gateway client) are unrelated
classes; import the one you mean.

## Tests

```bash
pip install ".[dev]"
python -m pytest client_tests -q
```

The client's own directory is named `client_tests` rather than `tests` on
purpose: the private repository that builds this client already has a `tests`
namespace, and a second `tests` package inside a directory that goes on
`sys.path` shadows it. CI runs the same command on push.
