
## Purpose:

The purpose of MIR is to create a universal, non-partisan, human and machine-readable format for reference metadata related to artificial intelligence research models, algorithms, tensor shapes, libraries, function expressions, and any other property required to operate the models. As this information rapidly accumulates, the intent of MIR is to function as both an archive and a hyperlink system directing users or programming functions to the essential parameters for models and their operation conditions. Focus is on diffusion models, LLM models, and LoRA, but any kind of model can be described and included in the work.

The remainder of this repo is example code included beside the schema. This is an extension of our HuggingFace [model state dict repo](https://huggingface.co/darkshapes/MIR)

## Definitions:

Like other URI schema, the order of the identifiers roughly indicates their specificity from left (broad) to right (narrow)
Current entries are listed in the [template](https://github.com/darkshapes/MIR/blob/efd2d82dca61beccf432cb16373cdd6788e658db/mir/mir_template.json)

### Domains

- `dev`: Varying local neural network layers, in-training, pre-release, items under evaluation, likely in unexpected formats. Files.<br>
- `model`: Static local neural network layers. Publicly released machine learning models with an identifier in the database. Files.<br>
- `operations`: Varying global neural network attributes, algorithms, optimizations and procedures on models. Equations or library functions.<br>
- `info`:  Static global neural network attributes, parameters with an identifier in the database. Metadata.<br>

### Architecture
Broad and general terms for system architectures. Example:

- `dit`: Diffusion transformer, typically Vision Synthesis
- `unet`: Unet diffusion structure
- `art` : Autoregressive transformer, typically LLMs
- `lora`: Low-Rank Adapter (may work with dit or transformer)
- `vae`: Variational Autoencoder
...
- etc

### Series
Foundational network and technique types.

### Compatibility
Implementation details based on version-breaking changes, configuration inconsistencies, or other conflicting indicators that have practical application.

### Goals
- Standard identification scheme for **ALL** fields of ML-related development
- Simplification of code for model-related logistics
- Rapid retrieval of resources and metadata
- Efficient and reliable compatibility checks
- Organized hyperparameter management


### CLI commands
```
nnll-hash    - Hash the layer metadata from a directory of models and write out to console.
nnll-parse   - Process metadata headers from model file/directory and write to JSON files.
nnll-find    - Query model layer JSON/txt files (🤗 index.json, or JSON from `nnll-parse`)
nnll-index   - (run from root folder only) Generate a project table of contents
```

> <details> <summary>Why not use `diffusion`/`sgm`, `ldm`/`text`/hf.co folder-structure/brand or trade name/preprint paper/development house/algorithm</summary>
>
> - The format here isnt finalized, but overlapping resource definitions or complicated categories that are difficult to narrow have been pruned
> - Likewise, definitions that are too specific have also been trimmed
> - HF.CO become inconsistent across folders/files and often the metadata enforcement of many important developments is neglected
> - Development credit often shared, [Paper heredity tree](https://www.connectedpapers.com/search?q=generative%20diffusion), super complicated
> - Algorithms (esp application) are less common knowledge, vague, ~~and I'm too smooth-brain.~~
> - Overall an attempt at impartiality and neutrality with regards to brand/territory origins
> </details>

> <details><summary>Why `unet`, `dit`, `lora` over alternatives</summary>
>
> - UNET/DiT/Transformer are shared enough to be genre-ish but not too narrowly specific
> - Very similar technical process on this level
> - Functional and efficient for random lookups
> - Short to type
> </details>

> <details><summary>Roadmap</summary>
>
> - Decide on `@` or `:` delimiters (like @8cfg for an indistinguishable 8 step lora that requires cfg)
> - crucial spec element, or an optional, MIR app-determined feature?
> - Proof of concept generative model registry
> - Ensure compatability/integration/cross-pollenation with [OECD AI Classifications](https://oecd.ai/en/classification)
> - Ensure compatability/integration/cross-pollenation with [NIST AI 200-1 NIST Trustworthy and Responsible AI](https://www.nist.gov/publications/ai-use-taxonomy-human-centered-approach)
> </details>

![image/png](https://cdn-uploads.huggingface.co/production/uploads/65ff1816871b36bf84fc3c37/NWZideVk_pp_4OzQDl96w.png)

massive thank you to [@silveroxides](https://huggingface.co/silveroxides) for phenomenal work collecting pristine state dicts and related information

#