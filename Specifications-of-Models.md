<details><summary>

#### [Suzume Llama 3 8B Orpo Borda](https://huggingface.co/darkshapes/suzume-llama-3-8B-multilingual-orpo-borda-top25-gguf)<hr>
</summary>


</details>
<details><summary>

#### [Aya 23 8b](https://huggingface.co/darkshapes/aya-23-8b-gguf)<hr>
</summary>

> An 8-billion-parameter model by Cohere/CohereForAI that speaks 23 different languages. A blend of original models Command-R and Aya 101. Datasets were all developed in-house by natural speakers and very thoroughly documented [here](https://arxiv.org/abs/2402.06619).

Example Prompts:

```
Translate to English: Aya cok dilli bir dil modelidir
```
```
भारत में इतनी सारी भाषाएँ क्यों हैं?
```
```
Anneme onu ne kadar sevdiğimi anlatan bir mektup yaz
```
</details>
<details><summary>

#### [Mistral 7B v0.3 Chinese Chat](https://huggingface.co/darkshapes/mistral-7b-v0.3-chinese-chat-4bit)<hr>
</summary>

> A 7-billion-parameter language model based on Mistral Instruct and Orpo fine-tuned especially for Chinese & English use. Performs better than the OpenOrca model in both languages. Excels in mathematics, roleplay, tool control, coding, and translation tasks.

Example Prompts:

```
简要地介绍一下什么是机器学习
```
```
扮演诸葛亮用文言文与我对话，听懂了吗？
```
```
Roleplay Shakespeare. Write a poem about artificial intelligence.
```

</details>
<details><summary>

#### [Mistral 7B OpenOrca-OAsst](https://huggingface.co/darkshapes/mistral-7b-openorca-oasst_top1_230825v2-gguf)
</summary>

> This is a 7-billion-parameter language model based on Mistral and fine-tuned by OpenOrca with the addition of the OpenAssist dataset. It's a very capable model that works well for many tasks, supporting 20 different languages while outperforming models multiple sizes larger. It can perform just about any language task you ask of it.
The data comes from a collection of volunteer contributors from the OpenAssistant project, along with OpenOrca's synthetic datasets.
The process to trim this model to size was completed on 8 A6000 GPUs for 62 hours, which suggests an equivalence to the carbon emissions of a gasoline car driving 20-25 kilometers/12-15 miles. The Mistral base is also open source and trained on non-proprietary data.

Example prompts:

```
I'm looking for an efficient Python script to output prime numbers. Can you help me out? I'm interested in a script that can handle large numbers and output them quickly. Also, it would be great if the script could take a range of numbers as input and output all the prime numbers within that range. Can you generate a script that fits these requirements? Thanks!
```
```
Estoy desarrollando una REST API con Nodejs, y estoy tratando de aplicar algún sistema de seguridad, ya sea con tokens o algo similar, me puedes ayudar?
```
</details>
<details><summary>

#### [Mistral 7B 0.3 Chinese Chat 4bit](https://huggingface.co/darkshapes/mistral-7b-v0.3-chinese-chat-4bit)<hr>
</summary>


</details>
<details><summary>

#### Codeninja 1.0 OpenChat-7b<hr>
</summary>

> A 7 billion-parameter coding model based on OpenChat. There are over 400,000 coding instructions, most of which are synthetic or produced in-house by the dataset creators. It can write in languages like Python, C, C++, Rust, Java, JavaScript, and it has a large context window size to help understand project-level code.

Example prompt:

```
You are an AI programming assistant, utilizing the CodeNinja model and you only answer questions related to computer science.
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

> A model of 7-billion-parameters based on Llama2 for writing and role-playing by [PygmalionAI](https://github.com/PygmalionAI).
The data was collected and trained by volunteer role-players expressly for roleplaying. An example system prompt looks like this:

```
<|system|>Enter RP mode. Pretend to be {{char}} whose persona follows:

{{persona}}

You shall reply to the user while staying in character, and generate long responses.
```
```
Laura De Farnese's Persona: *Laura De Farnese gracefully brushes a strand of her golden hair behind her ear and begins to speak,* This young lady's main traits include competence in leadership, intelligence, charm, and technique. Furthermore, I am proficient in multiple languages, an avid reader, and possess a natural talent for understanding complex information.
```
</details>

##### You can find our curated collection of models at [https://huggingface.co/darkshapes](https://huggingface.co/darkshapes)
##### If you have made or found a model that isn't on this list and fits the following criteria, we'd love to hear about it!

###### Essential model attributes for inclusion:

- [x] **Sized or quantized (or able to be) for home computing requirements**
- [x] **Open-source code/weights available**

###### Encouraged model attributes for inclusion:

- [x] Multilingual
- [x] **No Scraped Datasets**
- [x] Carbon emissions data
- [x] Training specifics
- [x] Admission and documentation of bias
- [x] Prohibited use disclaimer

[Contact us on our discord](https://discord.gg/RYaJw9mPPe)
[or on huggingface!](https://huggingface.co/darkshapes)

If we're mistaken on our facts please let us know!
