##### You can find our curated collection of models at [https://huggingface.co/darkshapes](https://huggingface.co/darkshapes)

###### Essential model attributes:

- [x] **Sized for home computing**
- [x] **Open-source code**
- [x] **No Scraped Datasets**

###### Encouraged model attributes:

- [x] Multilingual
- [x] Carbon emissions data
- [x] Training specifics
- [x] Admission and documentation of bias
- [x] Prohibited use disclaimer

Users should be legal adult age before using these products since most models are capable of generating adult-level prompts.

### Mistral 7B OpenOrca-OAsst
Mistral 7B OpenOrca-OAsst is a 7-billion parameter OpenOrca project model tuned on OpenAssist data. It's a very capable model that works well for many tasks, supporting 20 different languages while outperforming models multiple sizes larger. It can perform just about any language task you ask of it.
The data comes from a collection of volunteer contributors from the OpenAssistant project, along with OpenOrca's synthetic datasets.
The training was done for 7b OpenOrca on 8 A6000 GPUs for 62 hours, which suggests an equivalence to a gasoline car driving 20-25 kilometers/12-15 miles. The Mistral base model is also open source and trained on non-proprietary data.

Example prompts look like this:

```
<|im_start|>user
I'm looking for an efficient Python script to output prime numbers. Can you help me out? I'm interested in a script that can handle large numbers and output them quickly. Also, it would be great if the script could take a range of numbers as input and output all the prime numbers within that range. Can you generate a script that fits these requirements? Thanks!<|im_end|>
<|im_start|>assistant
```
```
<|im_start|>user
Estoy desarrollando una REST API con Nodejs, y estoy tratando de aplicar algún sistema de seguridad, ya sea con tokens o algo similar, me puedes ayudar?<|im_end|>
<|im_start|>assistant
```

### Pygmalion 2
A llama 2 model of 7 billion parameters for role-playing by [PygmalionAI](https://github.com/PygmalionAI).
The data was trained by volunteer roleplayers. An example system prompt looks like this:

```
<|system|>Enter RP mode. Pretend to be {{char}} whose persona follows:

{{persona}}

You shall reply to the user while staying in character, and generate long responses.
```