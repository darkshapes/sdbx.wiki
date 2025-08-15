# [darkshapes/MIR](https://github.com/darkshapes/MIR)<br><sub>URI Naming Schema for AIGC/ML work. </sub>
## Purpose:

The purpose of MIR is to create a universal, non-partisan, human and machine-readable format for reference metadata related to artificial intelligence research models, algorithms, tensor shapes, libraries, function expressions, and any other property required to operate the models. As this information rapidly accumulates, the intent of MIR is to function as both an archive and a hyperlink system directing users or programming functions to the essential parameters for models and their operation conditions. Focus is on diffusion models, LLM models, and LoRA, but any kind of model can be described and included in the work.

### Goals
- Standard identification scheme for **ALL** fields of ML-related development
- Simplification of code for model-related logistics
- Rapid retrieval of resources and metadata
- Efficient and reliable compatibility checks
- Organized hyperparameter management


> [!NOTE]
> ## Example:
> ## mir : model . vit . clip-vit-large-patch14 : stable-diffusion-xl-1
>
>
> ```
>     mir   : info   .    lora      .  hyper :   flux1-dev
>      ↑       ↑           ↑             ↑            ↑
> [Protocol]:[Domain].[Architecture].[Series]:[Compatibility]
> ```


<details><summary>Definitions:

</summary>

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
- `vit` : Vision transformer, typically Vision or Vision Classification, sometimes Audio
- `art` : Autoregressive transformer, typically LLMs
- `lora`: Low-Rank Adapter (works in tandem with others)
- `vae`: Variational Autoencoder (works in tandem with others)
...
- etc

### Series
Foundational network and technique types.

### Compatibility
Implementation details based on version-breaking changes, configuration inconsistencies, or other conflicting indicators that have practical application.


</details>


### CLI commands
```
mir    - Generate a MIR URI database from the dependencies available to the machine
```

![image/png](https://cdn-uploads.huggingface.co/production/uploads/65ff1816871b36bf84fc3c37/NWZideVk_pp_4OzQDl96w.png)

massive thank you to [@silveroxides](https://huggingface.co/silveroxides) for phenomenal work collecting pristine state dicts and related information

#