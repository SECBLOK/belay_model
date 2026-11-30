# belay-1

belay-1 is a small on-device classifier that finds secrets and personal data in
the content an AI coding agent is about to send to a cloud model: file bodies,
tool output, prompts, diffs, logs and OCR'd screenshots. It tags the sensitive
character spans and feeds a policy that decides to **allow**, **redact** or
**block** the content. It is the model inside the
[Belay](https://github.com/SECBLOK/belay) Router, and it runs locally through
ONNX Runtime, so nothing is sent anywhere to be classified.

- **Version:** 0.2.0-rc1 (release candidate, preview)
- **Base model:** [ModernBERT-base](https://huggingface.co/answerdotai/ModernBERT-base)
  (22 layers, hidden size 768, 8,192-token context), fine-tuned with a
  token-classification head and a document-category head
- **Licence:** Apache-2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE))
- **Language:** English

## Download

The weights are attached to the
[v0.2.0-rc1 release](https://github.com/SECBLOK/belay_model/releases/tag/v0.2.0-rc1).
This repository holds everything else in the bundle.

| File | Size | What it is |
|---|---|---|
| `model.onnx` | 598 MB | fp32 ONNX graph (release asset only) |
| `tokenizer.json`, `tokenizer_config.json` | 3.6 MB | ModernBERT tokenizer plus the `[KIND]`, `[PATH]` and `[BODY]` special tokens |
| `labels.json` | 1 KB | the 47 BIO tags and 7 document categories |
| `calibration.json` | 1 KB | per-label span thresholds, category temperatures and thresholds, the review band, and switches for the explicit-evidence rules and dropped labels |
| `manifest.json` | 1 KB | SHA-256 of every file above |

`manifest.json` has SHA-256
`fe553020652513941fcfeb85abe066bfca25dda0c9bf58cf76d161134ac8d02c`.

With the Belay Router installed, this downloads the bundle, checks every
hash and installs it:

```bash
belay model pull --from https://github.com/SECBLOK/belay_model/releases/download/v0.2.0-rc1 --sha256 fe553020652513941fcfeb85abe066bfca25dda0c9bf58cf76d161134ac8d02c
```

## What it detects

23 span labels in 5 categories, emitted as 47 BIO tags (`O` plus `B-` and
`I-` for each label):

| Category | Labels |
|---|---|
| secret | `SECRET.API_KEY`, `SECRET.CLOUD_CREDENTIAL`, `SECRET.PRIVATE_KEY`, `SECRET.PASSWORD`, `SECRET.ACCESS_TOKEN`, `SECRET.CONNECTION_STRING` |
| pii | `PII.PERSON_NAME`, `PII.EMAIL`, `PII.PHONE`, `PII.ADDRESS`, `PII.NATIONAL_ID`, `PII.DATE_OF_BIRTH`, `PII.IP_ADDRESS` |
| phi | `PHI.MEDICAL_RECORD_NUMBER`, `PHI.HEALTH_CONDITION`, `PHI.MEDICATION`, `PHI.HEALTH_PLAN_ID` |
| financial | `FIN.CARD_NUMBER`, `FIN.CARD_SECURITY_CODE`, `FIN.BANK_ACCOUNT`, `FIN.IBAN`, `FIN.ROUTING_NUMBER` |
| injection | `INJECTION.PROMPT` (switched off in this release, see below) |

The category head also scores two document-level categories that have no span
label: `customer_data` (bulk records about people) and `confidential` (an
internal business document).

The decision comes from a fixed policy over the calibrated outputs, not from
the model directly. Roughly: private keys, bulk person records, confidential
documents, health facts tied to a person, and card numbers with their security
code are blocked; other sensitive values are redacted; everything else is
allowed. Spans scored just under their threshold are marked for review.

## Running it

**Inputs:** `input_ids` and `attention_mask`, both int64 `[batch, tokens]`.
**Outputs:** `token_logits` `[batch, tokens, 47]` and `cat_logits` `[batch, 7]`.

Each chunk is tokenized as `[KIND] <kind> [PATH] <path> [BODY] <content>`,
where kind is one of `file`, `tool_output`, `prompt`, `diff`, `log`,
`request_block` or `image_ocr`. Long content is split into chunks of 2,048
tokens that overlap by 256. A token's sensitivity score is
`1 - softmax(token_logits)[O]`. Category logits are divided by `cat_T` before
the sigmoid. Spans are decoded from the BIO tags, merged across chunks and kept
when they clear their `span_tau` threshold.

The reference implementation of the whole path (tokenizing, chunking,
decoding, thresholds, evidence rules and policy) is the `belay-classifier`
crate in the Belay repository, under `belay-router/classifier`. On 1,122
synthetic test documents its decisions match the Python reference used in
training exactly, on CPU and on DirectML.

## Evaluation

All numbers use this release's `calibration.json`, with the explicit-evidence
rules on and `INJECTION.PROMPT` dropped.

### Synthetic test sets

Most of these sets come from the same generators as the training data but
use held-out templates, formats and vocabularies. Span F1 is strict
character-level F1.

| Set | Documents | Span F1 | Secret recall | PHI block recall | Clean documents flagged |
|---|---|---|---|---|---|
| in-distribution test | 6,284 | 0.968 | 0.999 | 0.995 | 0.1 % of hard negatives |
| held-out formats (test_ood) | 6,250 | 0.815 | 0.999 | 0.999 | 1.6 % of hard negatives |
| Nemotron-PII test split | 3,000 | 0.936 | 0.986 | 1.000 | n/a |
| developer false-positive set | 536 | n/a | n/a | n/a | 1.3 % |
| real OCR'd images | 469 | 0.542 | 0.963 | 0.939 | 12.3 % of hard negatives |

16 of 17 hand-written canary documents pass. The one failure,
an X12 837 health claim, gets the right decision (block) but misses its
health plan ID span.

### Real agent sessions

belay-1 was also checked on a private, hand-labelled set of 489 documents
taken from real AI coding-agent sessions: tool output, file reads, web search
results and prompts. None of them were used for training. The set is split
into a dev half (250 documents), on which the secret threshold cap in
`calibration.json` was fitted, and a test half (239 documents), which was used
only for scoring.

| Set | Sensitive documents caught | Clean documents flagged | Documents with secrets caught |
|---|---|---|---|
| dev | 116 / 147 | 8 / 103 | 44 / 48 |
| test | 100 / 123 | 16 / 116 | 35 / 39 |

## Limitations

- **Prompt-injection detection is off.** `INJECTION.PROMPT` is listed in
  `drop_labels` because its accuracy is well below the bar. Do not rely on
  belay-1 to catch prompt injection.
- **Real content is harder than synthetic content.** On the real test half it
  missed 23 of 123 sensitive documents. Most misses were person names,
  national IDs, addresses and bank account numbers inside shell output, file
  reads and web search results, and documents that should have been blocked
  as bulk customer records or confidential documents.
- **False positives on public names.** Names of authors, people quoted in
  search results and similar public text are sometimes tagged as
  `PII.PERSON_NAME`.
- **OCR'd images are weak.** Span F1 on real OCR output is 0.54, and 12 % of
  clean OCR'd documents are flagged.
- **English only.**
- **The policy is part of the product.** Use the decoding and policy in
  `belay-classifier`, not raw argmax tags.

## Training data

belay-1 0.2.0-rc1 was trained on 151,137 documents:

| Source | Documents | Licence |
|---|---|---|
| SECBLOK synthetic generators | 136,137 | our own (fictitious values only) |
| [nvidia/Nemotron-PII](https://huggingface.co/datasets/nvidia/Nemotron-PII), train split | 10,000 | CC BY 4.0 |
| [gretelai/synthetic_pii_finance_multilingual](https://huggingface.co/datasets/gretelai/synthetic_pii_finance_multilingual) | 5,000 | Apache-2.0 |

The synthetic generators produce format-valid fake values (Luhn-valid cards,
mod-97 IBANs, checksummed routing numbers, provider-shaped API keys, PEM
blocks) inside realistic carriers such as dotenv files, SQL dumps, CI
configs, logs, clinical notes and simulated OCR. They also produce hard
negatives: documented example keys, placeholders, hashes and test fixtures
that look sensitive but are not. Every sensitive-looking value in them is
made up.

No real user data was used for training. The real-session documents above
were used only for evaluation and for fitting one threshold.

## Licence

Apache-2.0. belay-1 is a fine-tuned derivative of ModernBERT-base (Apache-2.0)
and was trained in part on Nemotron-PII (CC BY 4.0) and Gretel's
synthetic_pii_finance_multilingual (Apache-2.0). See [NOTICE](NOTICE) for the
attributions.
