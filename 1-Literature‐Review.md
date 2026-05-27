* Ahmet Buğra ARSLAN
* Ege ALTUĞ
* Eren TÜRKMEN
* İbrahim Efe ÇELEMEN
* Yaşar Kağan ŞAHBAZ

# Table of Contents

* [Abstract](#abstract)
* [Introduction](#introduction)
* [AI-Based Information Retrieval](#ai-based-information-retrieval)
  * [Limitations of LLMs](#limitations-of-llms)
  * [Retrieval-Augmented Generation (RAG)](#retrieval-augmented-generation-rag)
  * [Information Retrieval and Ranking Methods](#information-retrieval-and-ranking-methods)
  * [Web Data Acquisition and Real-Time Information Sources](#web-data-acquisition-and-real-time-information-sources)
  * [Comparison with Existing AI-Powered Search Systems](#comparison-with-existing-ai-powered-search-systems)
* [Project Goals and Problem Definition](#project-goals-and-problem-definition)
* [Technologies and Tools](#technologies-and-tools)
* [Methodology](#methodology)
  * [System Overview](#system-overview)
  * [Data Acquisition Layer](#data-acquisition-layer)
  * [Retrieval and Ranking](#retrieval-and-ranking)
  * [Reasoning and Output Generation](#reasoning-and-output-generation)
* [System Architecture](#system-architecture)
  * [Levels](#levels)
  * [Design Principle](#design-principle)
  * [Reliability Considerations](#reliability-considerations)
* [Conclusion](#conclusion)
* [References](#references)

# Abstract
---
Acquiring accurate and up-to-date information is as essential as it is challenging for students,
researchers and professionals. Large Language Models (LLMs) offer fast, conversational access to
knowledge but rely on static training data and exhibit hallucination behaviour on time-sensitive
queries. Conversely, search engines surface fresh content but force the user to manually evaluate
and synthesise across sources.

This project delivers an AI-Powered Web Research Assistant that bridges that gap: a locallyhosted research agent that performs live web retrieval via search APIs, classifies sources by
reputation tier, runs an LLM as a reasoning/summarisation layer over the retrieved evidence
(Retrieval-Augmented Generation), and presents the answer to the user together with transparent
source citations and continuous trust signals.

The CENG 407 phase produced the literature review, product specification and high-level
architecture. The CENG 408 phase delivered a fully working end-to-end implementation: a
FastAPI backend, a single-page web UI, three swappable local LLMs through Ollama (Llama 3.1
8B, Qwen 2.5 7B, Llama 3.2 3B), real-time Server-Sent Events tracing, persistent chat memory, a
24-hour result cache, source-quality tiering with continuous trust metrics and a complete test harness. The architecture was revised during 408 in three significant ways which are documented
in Section 4.
This report carries forward the parts of the 407 deliverable that remain valid, revises the
architecture section to reflect the as-built system, and adds three new sections required by the 408
specification: Implementation Details (with an iteration log of every meaningful design change
made during the semester), Testing & Validation, and Conclusion & Future Work. 

# Introduction
---
Reliable access to valid, up to date information is a critical requirement for both organizations and individuals alike. While modern search engines can provide an extensive amount of data, they also require users to spend valuable time going through multiple sources to verify validity of information.

The development of AI systems in the past 5 years has changed how users utilize acquiring information with their ability to reason and respond to queries. The core problem with these models is their reliance on pretrained data, meaning their knowledge is limited to the time of their training [1]. As a result, these models cannot be guaranteed to stay up to date on live events, news, technological advances and scientific breakthroughs.

Another challenge is how large language models (LLMs) reason. Instead of retrieving facts like a search engine, they generate text based on the patterns they were fed while training them, which can result in claims that look valid but are actually false, known commonly as hallucinating [2][3].

Developments in Retrieval Augmented Generation (RAG) help alleviate these limitations by combining the generative aspects of LLMs with external sources [4][5]. Instead of being limited to just pre-trained data, the model can supplement its knowledgebase with relevant information from online databases. This makes sure that the model can supply up to date information without needing to retrain the model itself.

The AI model will be integrated with web crawlers and access to search engine APIs, as well as news aggregators, to increase access to valid information without needing to use expensive databases. The system combines these technologies and a reasoning model to deliver concise answers that are backed up by sources in response to queries. This will improve overall reliability and practicality when compared to traditional Large Language Models.

# AI-Based Information Retrieval
---

### Limitations of LLMs
Large Language Models are AI models that get trained on extremely large amounts of text and other types of data, which they store in parametric memory (weights). Their knowledge base does not evolve after the initial training until it is retrained [1].

The main drawback of this is that any new dataset, discovery, event and breakthrough after this final training cutoff won’t exist in its memory and thus won’t be available for queries. This results in users not having access to the information they seek, or having access to faulty information, since LLMs often “choose” to generate answers without evidence when they don’t have the necessary data in their knowledge base [2].

LLMs without an external learning environment cannot reliably be used by individuals or organizations looking to gather timely and verifiable information [4][5]. Integrating AI systems with the means to acquire external data, core principle being learning without retraining, allows them to supply users with much more reliable answers.

### Retrieval-Augmented Generation (RAG)
Retrieval-Augmented Generation is the solution to problems that come with a LLM’s parametric memory [4]. Instead of relying on internal weights, RAG allows external context to be used before generation.

When a query is made, the system will access a database and integrate the results into its own reasoning capabilities. In effect this allows the model to generate responses based on its internal weights and external data. This not only allows the model to respond with accurate information, but it also decreases the rate at which hallucination will occur.

There are 2 distinct stages of retrieval-generation. The input query is converted to a form which is suitable for searching in external databases. The model then evaluates the relevance of the results and returns top candidates [4]. In the second stage the retrieved documents are added to the model’s internal reasoning system. The language model’s output is thus shaped both by its learned parameters as well as the information acquired during retrieval.

The added benefit is the increased transparency, as the model can directly cite sources, allowing users to reach the source of the information, as well as reducing hallucination since the model does not need to rely on its own potentially outdated database [6]. Since this method is far cheaper than retraining entire models, retrieval-based systems are increasingly favored in research and production fields.

### Information Retrieval and Ranking Methods
The efficiency of RAG based models depends on retrieval quality. Even the strongest LLMs can supply users with unreliable answers if the retrieved information is outdated or irrelevant. Certain Information Retrieval (IR) methods play a central role in making sure that the retrieval of data is as reliable as possible.

Early IR methods include sparse retrieval models such as TF-IDF and BM25 [7][8]. Both of those approaches evaluate individual terms based on the frequency at which they were repeated in a document. BM25 considers three factors: term frequency (how common the term is in the given document), inverse document frequency (how rare a term is in the given document) and document length normalization [8]. These three metrics provide a statistical basis to determine how relevant a document is to the users’ queries.

While sparse retrieval models are powerful tools when exact term matches are available, they fall short with semantic relationships. For example, “latest AMD GPU release” and “recent video card launch” refer to similar concepts, but they don’t share common terms between them.

Due to these limitations, advanced systems utilize dense retrieval techniques built on neural networks. Instead of comparing distinct words, terms and queries are mapped into vector spaces that can simulate semantic similarity [9][10]. As a result, conceptually similar content can be retrieved even if the distinct terms are completely different.

A modern IR system utilizes both models at the same time. Sparse models offer far more precise outputs, while dense models cover the main weakness of sparse models [9].

### Web Data Acquisition and Real-Time Information Sources
For applications requiring up-to-date knowledge, relying on static databases is not enough. To gather as much current information as possible, the system gathers information from external sources utilizing search engine APIs and web crawlers, focusing on public datasets and online documentation [11].

Web crawlers automatically navigate URLs, parsing HTML, downloading content and extracting raw data. The acquired content often isn’t usable at its raw form and requires preprocessing. Certain components must be removed from its contents such as HTML markups, scripts and possible advertising elements.

Post-clean data is then segmented into chunks that retain comprehensible units of information. These chunks are stored in an index that the system can quickly access when it receives a query. Potential problems with this approach are that websites can block web crawlers via rate limits or CAPTCHAs.

Multiple web requests can also cause high system latency. Using search engine APIs whenever possible and optimizing the system by incorporating parallel crawling, caching and limiting retries can help to overcome these problems [11].

### Comparison with Existing AI-Powered Search Systems
In recent years, several AI-based systems have been introduced with the goal of combining natural language interaction and web-based information retrieval. Examples such as ChatGPT with web access and Google’s Gemini Web Search attempt to reduce the limitations of static Large Language Models by incorporating online data.

While these systems improve access to recent information, they still face shortcomings. ChatGPT is mainly designed as a conversational and reasoning-oriented model. When browsing features are enabled, it can retrieve information from the web and summarize it effectively. However, the retrieval process is not transparent to the user. It is often unclear which sources are selected, how they are ranked or how much the final answer relies on retrieved content versus pretrained knowledge. This lack of clarity can reduce trust, especially in cases where accuracy and verifiability are important.

Gemini Web Search integrates generative AI directly into a traditional search engine pipeline. This allows it to provide fast and up-to-date summaries based on indexed web content. While this approach performs well for quick overviews, it generally offers limited insight into the reasoning process behind the generated answers. The system does not explicitly show how conflicting information is handled or why certain sources are preferred, which can limit its usefulness for deeper research tasks.

The system proposed in this project differs from these approaches by explicitly separating retrieval, ranking, and reasoning stages. External data is gathered and evaluated before being passed to the language model, which is used mainly for reasoning and summarization rather than fact generation. By prioritizing retrieved evidence, exposing the retrieval process, and allowing iterative refinement when information is insufficient or conflicting, the proposed system aims to provide more reliable and transparent results compared to existing AI-Powered search assistants.

# Project Goals and Problem Definition
---
Modern AI models possess impressive understanding and reasoning capabilities but they aren’t fully equipped to deal with constantly changing information. For users whose tasks require access to up to date facts, such as students, researchers and professionals, relying on pretrained models is not viable.

Using web search engines manually allows users to get current information but it falls short because of the effort to compare different sources of information in terms of validity and viability. On the other hand, LLMs can summarize effectively but they cannot reliably confirm the accuracy of the information.

An automated system that combines the reasoning ability of LLMs and the adaptability of search engines offers a solution to these problems. The performance of this model is based on three distinct metrics. These are retrieval, trust and efficiency.

* **Retrieval:** Users must be able to access current data, not just the information present in the trained dataset.
* **Trust:** The model must supply the user with identifiable sources to reduce misinformation.
* **Efficiency:** The information must be supplied after processing and must be in an human-readable format.

To fully meet these requirements, this project proposes an **AI-Powered Web Research Assistant**, which will integrate external data acquisition with AI inference. This assistant will retrieve information from the internet via search engine APIs, web crawlers and specialized content aggregators. The acquired knowledge is then used as an input for the already existing reasoning model, which can now utilize its own pretrained knowledge base and up to date information.

Compared to static AI models, the answers this model will output will contain more recent information and fewer inaccuracies. This project has 3 distinct goal dimensions:

**Functional goals:**
* Provide access to up to date information via web crawlers and search engine APIs.
* Output understandable responses that are based on valid sources.
* Minimize hallucinations and inaccuracies.

**Usability goals:**
* Reduce the need for users to rely on manual web searches.
* Offer an intuitive interface for users.

**Reliability goals:**
* Maintain accuracy in quickly changing data domains.
* Handle conflicting data.
* Avoid dependence solely on trained data.

Based on these objectives, the project aims to fill the void between web exploration and unreliable LLM generation. While this project doesn’t attempt to replace either search engines or LLMs, it combines both their strengths while trying to minimize their disadvantages.

# Technologies and Tools
---
The AI-Powered Web Research Assistant is developed using commonly available tools and frameworks that support web data retrieval, language processing and system integration. The focus is on practical and flexible technologies that allow experimentation and iterative improvement.

* **UI Component:** Can be implemented as a web or mobile application using **React.js** or **React Native**. These frameworks provide a simple way for users to submit queries and view responses in an interactive format.
* **Backend:** Handled using frameworks such as **Flask**, **FastAPI** or **Node.js**, which manage query processing, data retrieval and communication with the language model.
* **Database:** A system such as **PostgreSQL** or **MongoDB** may be used to store query logs, cached results and source metadata.
* **Data Acquisition:** The system combines structured access through search engine APIs (such as **Google** or **Bing**) with web crawling tools. Libraries including **Scrapy**, **BeautifulSoup**, **Requests** and **Newspaper3k** are used to extract and preprocess text from public web pages when APIs are unavailable.
* **AI Reasoning:** Performed using Large Language Models integrated through **Ollama**, enabling local execution of models such as **LLaMA** or **Mistral**.
* **NLP:** Additional language processing and summarization tasks may use **HuggingFace Transformers**, while basic text analysis is supported by libraries such as **spaCy** and **NLTK**.
* **Deployment:** Environment consistency can be managed using **Docker**. The system can also be deployed on cloud platforms such as **AWS**, **Google Cloud Platform** or **Microsoft Azure**.

These tools together provide a modular foundation for building a retrieval-based AI system, allowing components to be adjusted or replaced without changing the overall system structure.

# Methodology
---
The proposed system is a retrieval-based AI information assistant that combines the strengths of a large language model with external data sources. Its design is divided into three subdivisions: data retrieval, ranking and response generation. These components work together to output reliable, current information for user queries while minimizing inaccurate or outdated data.

### System Overview
The model operates in this order:
1.  User submits a query.
2.  The system translates the query into a retrieval-friendly form.
3.  External data is acquired through search engine APIs and web crawlers.
4.  Acquired data is processed and ranked according to relevance.
5.  The contents deemed most appropriate are passed to the reasoning model.
6.  The model generates a summarized output.

### Data Acquisition Layer
Data acquisition component deals with gathering current information. It utilizes multiple external sources to avoid depending on a single provider.
* Search engine APIs (Google, Bing, DuckDuckGo)
* Domain specific databases (news aggregators, government pages)
* Web crawlers
* Pre-existing databases if they are relevant and up to date

To reduce any potential biases and reduce the chance of outputting potentially misleading or inaccurate information, multiple data sources are used. Web crawlers parse pages to extract relevant texts while discarding unnecessary bits such as styling, banners, advertisement and script elements. After text extraction, these texts are grouped into chunks to aid in reasoning.

### Retrieval and Ranking
Once potential documents are collected and processed, the model decides which sources best match user’s query. A hybrid approach is utilized, combining sparse retrieval (precision) and dense retrieval (semantic similarity). Sparse method is effective for exact numbers and data, while dense method aids in conceptual reasoning and paraphrasing [7-10].

Potential data is then ranked using a weighted scoring formula which considers:
* Relevance to the query
* Source credibility (research papers and news sources are preferred)
* Timelines (recent pages are preferred)
* Redundancy (duplicate articles are culled)

Only top-k data is kept to be sent to the reasoning model, in order to avoid overwhelming it and to eliminate misleading responses.

**Iterative Information Refinement**
Instead of relying on a single retrieval, the system utilizes iterative cycles. After the initial set of documents is retrieved, the model evaluates whether the information is sufficient, ambiguous, or contradictory. When uncertainty is detected, the model generates additional search prompts and re-queries the web using more targeted keywords, new entities, or narrower time windows.

This enables the assistant to progressively converge toward more reliable answers, rather than producing a response based solely on incomplete evidence. The iterative approach also mitigates failure cases where the first retrieval returns low-quality pages, irrelevant snippets, or partial viewpoints.

### Reasoning and Output Generation
After ranking, the desirable data such as extracted paragraphs, article summaries, publications and valid sources are sent to the model prompt. The model bases its output on these inputs, which distinguishes it from a typical static LLM. The model then outputs concise and focused answers that can include supporting citations/references.

A problem the reasoning model can face is potentially conflicting information, as real life information does not necessarily agree perfectly. To mitigate misleading outputs, the system can utilize certain strategies:
* **Consensus Strategy:** If most sources support a claim, preferentially cite them.
* **Hierarchy Strategy:** Prefer peer-reviewed sources over informal ones.
* **Timeline Strategy:** Prefer more recent data between publications with different publication times.

# System Architecture
---
The system is composed of four sublevels:
1.  User interface level
2.  Query processing level
3.  Retrieval & Ranking level
4.  Reasoning & Output level

Each level is independent, but they communicate with each other to create a structure for data flow [14][15].

### Levels

**User Interface Level**
This is the level where the user interacts with the model. It allows users to input questions and see the outputs. Depending on design choices it can be implemented as a web or mobile application.

**Query Processing Level**
This level transforms user input into chunks which can be used by retrieval and reasoning components. This enables semantic understanding to allow the system to detect related content [12][16].

**Retrieval & Ranking Level**
This level utilizes search engine APIs and web crawlers to gather text that is suitable based on the user’s query, using both sparse and dense retrieval techniques [13][16]. After potential data is collected, they are ranked based on relevance, reliability and recency.

**Reasoning & Output Level**
This level is responsible for turning information into a human understandable output [12]. It bases its output based on the data provided by summarizing the content received and identifying potential uncertainties.

For the reasoning model, the system is designed to support local deployment through frameworks such as Ollama LLM. Running models locally provides key advantages: it prevents sensitive user queries from being transmitted to external vendors, guarantees reproducible outputs independent of remote service changes and avoids token-based pricing. Local execution also allows experimentation with specialized model variants without changing the retrieval pipeline [17].

### Design Principle
The AI-Powered Web Research Assistant prioritizes retrieved data over pretrained data [12][13]. The Large Language Model isn’t utilized as an answer generator, but instead as a reasoning and summarizing tool. This helps with LLMs main weaknesses, which are outdated data and unverifiable claims.

### Reliability Considerations
Obstacles such as API rate limits, page layout instability and crawler blocking are constraints that information retrieval systems can face [16]. The AI-Powered Web Research Assistant prioritizes structured API end points, respects robots.txt and uses polite crawling strategies. Retrieved pages are also cached to further reduce repeated requests. These measures ensure that retrieval errors happen less frequently and helps to improve overall reliability.

# Conclusion
---
AI-Powered Web Research Assistant aims to address the main limitation of Large Language Models when it comes to up to date information retrieval, which is their fundamental reliance on pretrained data parameters and their inability to validate current information.

Integrating external retrieval systems turns a standard LLM into an evidence based reasoning model that doesn’t rely entirely on static parameters. This approach reduces hallucination, increases fact reliability and allows the system to remain relevant without model retraining.

Architecturally the system is modular and transparent. Processes of retrieval, preprocessing, ranking and outputting are separate, while existing in the same data pathway. The language model functions as a reasoning tool rather than an information bank, which makes it suitable for individuals and organizations to use it as a fact acquiring tool.

While the system still faces certain constraints such as rate limitations, external data quality, ambiguity and data crawler blockage, the overall framework allows it to function more reliably than a standard LLM.

# References
---
1. T. B. Brown et al., *Language Models are Few-Shot Learners*, NeurIPS 2020
2. L. Huang et al., *A Survey on Hallucination in Large Language Models*, 2023
3. E. M. Bender, T. Gebru, A. McMillan-Major, S. Shmitchell, *On the Dangers of Stochastic Parrots: Can Language Models Be Too Big?*, FAccT 2021
4. P. Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*, NeurIPS 2020
5. K. Guu et al., *REALM: Retrieval-Augmented Language Model Pre-Training*, ICML 2020
6. R. Nakano et al., *WebGPT: Browser-Assisted Question-Answering with Human Feedback*, 2021
7. C. D. Manning, P. Raghavan, H. Schütze, *Introduction to Information Retrieval*, Cambridge University Press, 2008
8. S. E. Robertson, *The Probabilistic Relevance Framework: BM25 and Beyond*, Foundations and Trends in Information Retrieval, 2009
9. V. Karpukhin et al., *Dense Passage Retrieval for Open-Domain Question Answering*, 2020
10. N. Reimers, I. Gurevych, *Sentence-BERT: Sentence Embeddings Using Siamese BERT-Networks*, 2019
11. M. Padrón, *AI-Powered Web Scraping and RAG Systems*, Ardor Cloud Blog, 2025
12. IBM, *What is retrieval augmented generation (RAG)?*, IBM Think, 2024
13. Databricks, *What is Retrieval Augmented Generation (RAG)?*, Databricks Glossary, 2023
14. Humanloop, *8 Retrieval-Augmented Generation (RAG) Architectures You Should Know in 2025*, Humanloop Blog, 2025
15. Meilisearch, *Modular RAG: What it is, how it works, architecture & more*, Meilisearch Blog, 2025
16. lakeFS, *RAG Pipeline: Example, Tools & How to Build It*, lakeFS Blog, 2025
17. Microsoft Azure Tech Community, *Transform Your AI Applications with Local LLM Deployment*, Microsoft Tech Community Blog, 2025