<details><summary>

### Expand to read basic info on AI Models <hr>
</summary>

<details><summary>

###### Where does AI come from?
</summary>

> <s>When one checkpoint loves another one very much</s> AI models are designed by skilled teams of data scientists, programmers and researchers and targeted for general use or specific types of work such as medical treatment summarizing or coding. Usually this means they design an experiment, pass the experiment multiple times through a datacenter made from expensive graphics cards, and then test the results and pick the best candidate. The candidate model is turned into a 'checkpoint' so that its progress is saved and its files can be distributed.

</details>
<details><summary>

###### What kinds of resources are consumed in this process?
</summary>

> The training hardware may run constantly for 3-6 months, with an environmental impact equivalent to delivery driving. The reference data requires content on the magnitude of hundreds of thousands of files, which then create billions or even trillions of data points inside the system. 

</details>
<details><summary>

###### Where do the resources for AI come from?
</summary>

> This is the difficulty we wish to address in our model collection. Most commercial models claim data from the internet, often 'scraped' or collected by programs, or gathered by permission of EULAs from user-facing websites, or from IT company mergers and talent swapping. A lot of this practice cares little for the users who provided the samples, often locking up stores and selling back what was derived from our own information.

> Of course, there is also the matter of who funds the model creation as it is very expensive (ranging from tens of thousands to millions of dollars). Sometimes this information is hard to find, so we do our best to dig for sponsors and reveal them. For the models in our collection the sponsors are usually donations, grants, and other individual contributions.

</details>
<details><summary>

###### Are AI models learning from my interactions?
</summary>

> Since it is so resource intensive, most people don't have the hardware (or hundreds of thousands of interactions) at home required to train full-size base models. The models that can run on consumer hardware are checkpoints, often lowered in bit size just to be able to run. The data is frozen in time and it can't be added or subtracted from. You can't train them just from using them. They're too stupid.

> If you *wanted* to train a model, or fine tune an existing checkpoint, you might be able to, but it would require a lot of science. Graduate students of data computing fields might attempt it and succeed, for example.

> This doesn't apply if you use services online. A great deal of data is harvested from interactions with AI. We like offline work for this reason.

</details>
<details><summary>

###### Is AI copying me, or making its own decisions?
</summary>

> **No**. Emphatically. AI responses are just numbers that are calculated to reflect the statistical likelihood of human preference which are then converted from abstractions into content we understand. In other words, **AI has no 'idea' of what it is showing you, only a probability of numbers being considered _'correct'_**. It does not copy and paste anything - verbatim, or even stitched together - it only _weighs_ the likelihood of a success where the human likes the output.

> Of course, this doesn't stop a user (or potentially a model creator) from maliciously tasking AI in order to commit plagiarism, make false claims, and deceive others into believing it is real. This is why we believe it is important to understand what AI output looks like.

> Surprise, its only us humans doing bad things!

</details><hr>
</details>

<details><summary>

### Expand for details on the models in our collection<hr>
</summary>

<details><summary>

#### Aya 23 8b<hr>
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

#### Mistral 7B OpenOrca-OAsst<hr>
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
</details>

##### You can find our curated collection of models at [https://huggingface.co/darkshapes](https://huggingface.co/darkshapes)
##### If you have made a model that isn't on this list and fits the following criteria, we'd love to add you!

###### Essential model attributes for inclusion:

- [x] **Sized or quantized (or able to be) for home computing requirements**
- [x] **Open-source code available**
- [x] **No Scraped Datasets**

###### Encouraged model attributes for inclusion:

- [x] Multilingual
- [x] Carbon emissions data
- [x] Training specifics
- [x] Admission and documentation of bias
- [x] Prohibited use disclaimer

[Contact us on our discord](https://discord.gg/RYaJw9mPPe)
[or on huggingface!](https://huggingface.co/darkshapes)

If we're mistaken on our facts please let us know!
