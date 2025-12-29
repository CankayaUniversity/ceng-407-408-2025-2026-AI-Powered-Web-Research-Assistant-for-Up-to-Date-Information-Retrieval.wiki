# Table of Contents

* [Introduction](#introduction)
* [Product Vision](#product-vision)
  * [Purpose of the Product](#purpose-of-the-product)
  * [Target Users](#target-users)
  * [Problem Statement](#problem-statement)
  * [Value of the Product](#value-of-the-product)
  * [Product Differentiation](#product-differentiation)
* [Product Scope](#product-scope)
  * [Overall Scope](#overall-scope)
  * [In-Scope Features](#in-scope-features)
  * [Out of Scope Features](#out-of-scope-features)
  * [Constraints](#constraints)
* [Use Cases](#use-cases)
  * [Limitations of Use](#limitations-of-use)
* [Tools](#tools)
  * [Libraries and Frameworks](#libraries-and-frameworks)
  * [Software Technologies](#software-technologies)
  * [External Services](#external-services)
* [Success Criteria](#success-criteria)
* [Conclusion](#conclusion)

# Introduction
---
[cite_start]Artificial Intelligence has become a widely used tool by both individuals and organizations[cite: 248]. [cite_start]AI allows users to acquire valuable information via queries, but because AI models utilize static, pre-trained datasets, their knowledgebase does not necessarily stay up to date, limiting their ability to generate accurate answers for queries that require current and valid information[cite: 249].

[cite_start]Users trying to gather information about recent events, technological developments or newly published research papers often receive outdated information from Large Language Models (LLMs)[cite: 250]. [cite_start]The **AI-Powered Web Research Assistant for Up-to-Date Information Retrieval** aims to address this limitation by integrating LLMs with real time web search and retrieval systems[cite: 251].

[cite_start]As a result the LLM isn’t limited by its static database and can utilize the internet as an external knowledge base[cite: 252]. [cite_start]This combines the strengths of LLMs, namely reasoning and summarization, with an up to date information source[cite: 253]. [cite_start]By using the strengths of AI while trying to reduce the effects of its weaknesses, the proposed product seeks to deliver accurate and current responses to user queries[cite: 254].

[cite_start]This document defines the Product Vision & Scope of the project[cite: 255]. [cite_start]It outlines the purpose, targeted users, possible problems and features of the system[cite: 256].

# Product Vision
---
[cite_start]The AI-Powered Web Research Assistant is designed to provide reliable answers to questions that depend on current information[cite: 258].

### Purpose of the Product
[cite_start]The purpose of the AI-Powered Web Research Assistant is to provide valid & current answers that are based on real references to users’ queries that require up to date information[cite: 260]. [cite_start]The system is designed to overcome the limitations of Large Language Models[cite: 261].

[cite_start]Combining web research, data retrieval and the built-in reasoning capabilities of LLMs, the product aims to improve research and learning capabilities of users, especially for circumstances when access to up to date information is crucial[cite: 262].

### Target Users
[cite_start]The primary target users of the product are individuals and organizations that require access to reliable, up to date information[cite: 264]:
* [cite_start]University students [cite: 265]
* [cite_start]Researchers [cite: 266]
* [cite_start]Professionals who need timely information [cite: 267]
* [cite_start]Users interested in current events [cite: 268]

[cite_start]The system is based on a web/mobile application and aims to be accessible[cite: 269].

### Problem Statement
[cite_start]Regular LLMs generate their responses based on often outdated datasets they were trained on[cite: 271]. [cite_start]This can result in them delivering subpar answers[cite: 272]. [cite_start]On the other hand, search engines can give users access to current information but they require the user to manually sift through many different sources and evaluate the validity of the information available on the search engines, which is often time consuming[cite: 272].

[cite_start]This project aims to create a bridge between LLMs, which can lack accuracy and validity, and manually searching the web, which requires time and effort[cite: 273]. [cite_start]The project we are proposing attempts to fill the need of a system that retrieves accurate information from reliable sources, assesses its accuracy and generates easy to understand answers for users’ queries[cite: 274].

### Value of the Product
[cite_start]The AI-Powered Web Research Assistant is valuable because it combines the strengths of LLMs and web search engines[cite: 276]. [cite_start]The system automates the information retrieval, quality assessment and summarization processes[cite: 277].

Users benefit from:
* [cite_start]Time-effort efficiency [cite: 279]
* [cite_start]Improved confidence in the validity of results [cite: 280]
* [cite_start]Accurate summaries of information acquired from up to date sources [cite: 281]

[cite_start]This allows users to access knowledge while reducing the chances of misinformation and outdated results[cite: 282].

### Product Differentiation
[cite_start]Existing AI-powered research tools often rely on single knowledge sources and don’t necessarily provide transparency[cite: 284]. [cite_start]To combat this issue, this product utilizes iterative querying and conflict resolution[cite: 285]. [cite_start]The system retrieves information from multiple sources, compares results and any inconsistencies that may result[cite: 286]. [cite_start]The system also utilizes modular components such as custom search engines which allow for flexibility[cite: 287].

# Product Scope
---

### Overall Scope
[cite_start]The AI-Powered Web Research Assistant is a web/mobile application that allows users to submit real language queries and receive generated responses based on current data[cite: 290]. [cite_start]The system integrates web search engine databases and web crawlers with the built-in reasoning capabilities of a Large Language Model[cite: 291].

### In-Scope Features
[cite_start]The following features are included within the scope of the project[cite: 293]:
* [cite_start]A user interface that allows users to enter natural language queries and view generated responses[cite: 294].
* [cite_start]Integration with at least one web search API and web crawling tool[cite: 295].
* [cite_start]Retrieval of information from multiple online sources[cite: 296].
* [cite_start]Basic relevance filtering and ranking of retrieved documents[cite: 297].
* [cite_start]AI-based summarization of retrieved content[cite: 298].
* [cite_start]A conflict resolution mechanism that compares multiple sources to identify misinformation and decides on the validity of information[cite: 299].
* [cite_start]Presentation of answers with references and source links[cite: 300].

### Out of Scope Features
[cite_start]The following features are explicitly excluded from the scope of the project[cite: 302]:
* [cite_start]Retraining LLMs from scratch with a more up to date datasets[cite: 303].
* [cite_start]Advanced fact checking or verification[cite: 304].
* [cite_start]Multilingual query[cite: 305].
* [cite_start]Voice based conversational agents with long term memory[cite: 306].
* [cite_start]Automated legal or medical decision making capabilities[cite: 307].

### Constraints
* [cite_start]Potential rate limits and restrictions from search engine APIs[cite: 309].
* [cite_start]Variability in the quality and validity of data[cite: 310].
* [cite_start]Must comply with any ethical limitations such as respecting robot.txt restraints and user privacy[cite: 311].
* [cite_start]Restricted computational resources[cite: 312].

# Use Cases
---
[cite_start]The system is intended to support the following use scenarios[cite: 314]:

* [cite_start]**Current events research:** Users ask questions about recent events and the system retrieves and summarizes information from multiple current online sources[cite: 315].
* [cite_start]**Academic and Educational Research:** Students and researchers use the system to obtain summaries of recent studies, reports or technological developments along with references[cite: 316].
* [cite_start]**Technology and Industry Updates:** Users query the system for newly released products, software updates or industry trends and receive accurate information from relevant online publications[cite: 317].
* [cite_start]**General Information Retrieval:** Users seek quick, reliable answers to factual questions that require recent information without manually browsing multiple websites[cite: 318].

### Limitations of Use
[cite_start]There are several limitations that might impair the effectiveness of the system for its intended usage[cite: 320]:
* [cite_start]The accuracy of the responses generated by the LLM depend heavily on the availability and accuracy of the online sources[cite: 321].
* [cite_start]The system may not acquire data related to breaking news immediately due to retrieval delays[cite: 322].
* [cite_start]Not all retrieved information can be fact checked with the conflict resolution logic[cite: 323].
* [cite_start]There might not be enough valid information online[cite: 324].

# Tools
---
[cite_start]Many different tools will need to be utilized for the system to function properly[cite: 326]. [cite_start]These tools might change in the process of developing the system[cite: 327].

### Libraries and Frameworks

**AI and Natural Language Processing**
* [cite_start]**Ollama:** Will be used to run the local large language model[cite: 330].
* [cite_start]**LLaMa or Mistral:** Pretrained language models for their reasoning capabilities[cite: 331].
* [cite_start]**HuggingFace transformers:** For text summarization[cite: 332].
* [cite_start]**spaCy or NLTK:** For text preprocessing and linguistic analysis[cite: 333].

**Information Retrieval and Ranking**
* [cite_start]**BM25-based ranking:** Implementation for ranking[cite: 335].

**Web Crawling and Scraping**
* [cite_start]**BeautifulSoup:** For HTML parsing and content extraction[cite: 337].
* [cite_start]**Scrapy:** For web crawling[cite: 338].
* [cite_start]**Newspaper3k:** For extracting articles from news websites[cite: 339].

### Software Technologies

**Frontend**
* [cite_start]**React.js:** For web-based UI[cite: 342].
* [cite_start]**React Native:** For mobile application[cite: 343].

**Backend**
* [cite_start]**Flask, FastAPI or Node.js:** For backend implementation[cite: 345].

**Database**
* [cite_start]**PostgreSQL or MongoDB:** To store query logs, sources and data[cite: 347].

**Deployment**
* [cite_start]**Docker, AWS or Azure:** To give users an environment to interact with the system[cite: 349].

### External Services
* [cite_start]**Web search APIs:** Such as those from Google and Bing’s APIs will be utilized to access their databases[cite: 351].
* [cite_start]**News aggregation APIs:** Will used to access recent articles and news reports[cite: 352].

# Success Criteria
---
[cite_start]There are a couple of criteria to measure the success of the AI-Powered Web Research Assistant[cite: 354]:

* [cite_start]The system must consistently be able to retrieve current and valid information[cite: 355].
* [cite_start]Generated responses must be appropriate and aligned with the users’ queries[cite: 356].
* [cite_start]The system must be able to provide necessary references for the user to verify information[cite: 357].
* [cite_start]Given the system’s proposed utility to combine the strengths of LLMs with manual web searching, the system must demonstrate improvements over pre trained AI assistants that can’t access web resources, while increasing efficiency over manual web searching[cite: 358].

# Conclusion
---
[cite_start]This document defined the product vision and scope of the AI-Powered Web Research Assistant by clarifying its purpose, intended users and functional boundaries[cite: 360]. [cite_start]The system is designed to address the limitations of traditional AI models when dealing with queries that require up to date information, by combining web-based information retrieval with LLM’s reasoning capabilities[cite: 361].

[cite_start]The project focuses on building a system that can answer questions using current information from the web instead of relying on static knowledge[cite: 362]. [cite_start]The scope of the project is limited to provide usability for its purpose and to allow it to be realistically implemented[cite: 363].