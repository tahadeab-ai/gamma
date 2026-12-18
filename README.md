# gamma

[Repository license: Apache-2.0](LICENSE)
[![Notebook structure checks](https://github.com/tahadeab-ai/gamma/actions/workflows/pr-validation.yml/badge.svg)](https://github.com/tahadeab-ai/gamma/actions/workflows/pr-validation.yml)

[Jupyter notebook](docs/embeddinggemma/fine-tuning-embeddinggemma-with-sentence-transformers.ipynb) ·
[Sentence Transformers](docs/embeddinggemma/fine-tuning-embeddinggemma-with-sentence-transformers.ipynb)

This repository is a learning and reference copy of the Google Gemma Cookbook tutorial on fine-tuning EmbeddingGemma 2 with Sentence Transformers. The example uses a small synthetic dataset to compare semantic retrieval before and after fine-tuning.

- [Notebook in this repository](docs/embeddinggemma/fine-tuning-embeddinggemma-with-sentence-transformers.ipynb)
- [Upstream Google Gemma Cookbook notebook](https://github.com/google-gemma/cookbook/blob/main/docs/embeddinggemma/fine-tuning-embeddinggemma-with-sentence-transformers.ipynb)

The notebook credits Google LLC and includes an [Apache License 2.0 notice](https://www.apache.org/licenses/LICENSE-2.0).

The notebook was reviewed without executing it. Running the training example may require cloud compute. You can browse the example on GitHub without running any cells or using the optional Hugging Face login and model upload steps.

## Notebook Output Stripping (`nbstripout`)

To prevent accidentally committing notebook outputs or sensitive tokens, strip cell outputs before committing using [`nbstripout`](https://github.com/kynan/nbstripout):

### Using `pre-commit` (recommended)

```bash
pip install pre-commit
pre-commit install
```

This repo includes a `.pre-commit-config.yaml` that runs `nbstripout` automatically on staged `.ipynb` files.

### Using `nbstripout` as a Git filter

```bash
pip install nbstripout
nbstripout --install
```
