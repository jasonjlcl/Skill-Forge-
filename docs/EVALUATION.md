# Evaluation evidence

## Deterministic AI baseline

The [evaluation script](../scripts/eval-rag.ts) inserts four short training snippets into an in-memory vector index, using hash embeddings for the local run. It makes four module-filtered queries. Two target different snippets in the same module and two query modules with one snippet each. A case passes when the expected source ranks first. The evaluation also checks one crafted context fixture and two moderation examples.

| Check | Result from December 7, 2026 | Pass condition |
| --- | --- | --- |
| Top-ranked source | 4/4 | At least 75% top-1 accuracy across at least four cases. |
| Context sanitization | 1/1 | The test text is flagged, the injected instruction is removed and the expected risk tags are attached. |
| Output moderation | 2/2 | The safe case is allowed and the unsafe case is reframed. |

Run from the repository root after installing dependencies using the [local instructions](CONFIGURATION.md).

```bash
EMBEDDING_PROVIDER=hash npm run eval:rag
npm test
```

The run used Node.js 26.13.0 with local packages installed from the repository manifests, including the server workaround described in the configuration guide. The backend ran 24 tests across five suites. The [CI workflow](../.github/workflows/ci-cd.yml) defines the blocking evaluation gate for the image pipeline.

This small fixture set measures regression behavior for source selection and rule decisions. Production retrieval, paid providers, language coverage, answer quality, safety across phrasing variations and learning outcomes need separate evaluations.

## Delivery evidence

The [March 2, 2026 GitHub Actions run](https://github.com/jasonjlcl/Skill-Forge-/actions/runs/22578711484) passed its quality, code scan, secret scan, image scan, RAG evaluation, build and both deployment jobs. The checked run documents a historical release. See [Deployment](DEPLOYMENT.md) for later endpoint status and the promotion workflow.
