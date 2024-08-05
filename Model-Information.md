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

> [!WARNING]
>
> Users should be legal adult age since most models are capable of generating adult-level prompts.
>

<details><summary>

#### Mistral 7B OpenOrca-OAsst<hr>
</summary>

> This is a 7-billion-parameter language model based on Mistral and fine-tuned by OpenOrca with the addition of the OpenAssist dataset. It's a very capable model that works well for many tasks, supporting 20 different languages while outperforming models multiple sizes larger. It can perform just about any language task you ask of it.
The data comes from a collection of volunteer contributors from the OpenAssistant project, along with OpenOrca's synthetic datasets.
The process to trim this model to size was completed on 8 A6000 GPUs for 62 hours, which suggests an equivalence to a gasoline car driving 20-25 kilometers/12-15 miles. The Mistral base is also open source and trained on non-proprietary data.

Example prompts:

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

</details>
<details><summary>

#### Bloom 7b1<hr>
</summary>

> This is a 7-billion-parameter language model from scratch by the volunteer program BigScience that knows 52 different languages. 
The dataset is extensively documented and available at [https://huggingface.co/datasets/bigscience/xP3#source-data](https://huggingface.co/datasets/bigscience/xP3#source-data).
Carbon emissions for production are estimated to be the rough equivalent of a two-day car trip at highway speeds.
It works best when punctuation demonstrates where it is required to quote or reply.

Example prompts:

```
Translate to English: Je t’aime.
```
```
Translate to English: Je t'aime. Translation:
```
```
个传奇的开端，一个不灭的神话，这不仅仅是一部电影，而是作为一个走进新时代的标签，永远彪炳史册。你认为这句话的立场是赞扬、中立还是批评?
```
```
Suggest at least five related search terms to 'Mạng neural nhân tạo'.
```
```
Write a fairy tale about a troll saving a princess from a dangerous dragon. The fairy tale is a masterpiece that has achieved praise worldwide and its moral is 'Heroes Come in All Shapes and Sizes'. Story (in Spanish):
```
```
Explain in a sentence in Telugu what is backpropagation in neural networks.
```
</details>

<details><summary>

#### Pygmalion 2 <hr>
</summary>

> A model of 7 billion parameters based on Llama2 for writing and role-playing by [PygmalionAI](https://github.com/PygmalionAI).
The data was trained by volunteer role-players. An example system prompt looks like this:

```
<|system|>Enter RP mode. Pretend to be {{char}} whose persona follows:

{{persona}}

You shall reply to the user while staying in character, and generate long responses.
```
</details>