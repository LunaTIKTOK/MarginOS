# MarginOS

A local prototype that matches supplier invoices against purchase orders and contract pricing. It shows the records behind discrepancies such as duplicate invoices, quantity mismatches, and price differences. Ambiguous extraction goes to review. Identified exposure, verified recoverable amounts, and realized savings are tracked separately.

## Run the sample

Use Python 3.12. The sample uses generated records. Do not upload real invoices to a demo deployment.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
# Set a local SECRET_KEY in .env. Leave Stripe keys unset.
python -m scripts.seed_demo
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

The seed script provides a demo account. See the [test report](TEST_REPORT.md) for the checks run. Extraction and matching are rules-based, not an LLM. Billing is sandbox-only; the sample does not show customer savings or establish production isolation.

[Previous README and operational notes](https://github.com/LunaTIKTOK/MarginOS/commits/main/README.md)
