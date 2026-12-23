# Farhaan Mukarram
**AI Engineer | Software Engineer**

Software Engineer with 3+ years of experience building and delivering production web applications across the full development lifecycle. Experienced in integrating APIs and collaborating with product managers, designers and engineers to turn business requirements into reliable software.

Recently completed an MSc in Artificial Intelligence at the University of Edinburgh, gaining practical experience building LLM-powered applications, fine-tuning transformer models and evaluating AI systems in Python. Interested in working at the intersection of AI and software engineering, building reliable and useful AI-powered software.

---

## Projects

**Fine-grained Video Understanding in VLMs (MSc Dissertation)**

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![PYTORCH](https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![OPENCV](https://img.shields.io/badge/OPENCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![TRANSFORMERS](https://img.shields.io/badge/TRANSFORMERS-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
- Evaluated four open-weight Vision-Language Models (Qwen3-VL and InternVL3, 2B and 8B) on video counting and sequencing, using a 600-question benchmark curated from TVBench, TemporalBench and FAVOR-Bench.
- Tested for language bias by removing the video: sequencing accuracy stayed at 44–61% against 32% chance, suggesting benchmark scores can reflect language priors rather than visual reasoning.
- Measured the effect of input frame count (2 to 64 frames), finding counting accuracy peaked at 32 frames across all four models.
- Applied paired McNemar's tests with 95% confidence intervals across all comparisons.

<!--
**Mathematical Reasoning in LLMs**

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![PYTORCH](https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![TRANSFORMERS](https://img.shields.io/badge/TRANSFORMERS-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![WEIGHTS & BIASES](https://img.shields.io/badge/WEIGHTS%20%26%20BIASES-FFBE00?style=for-the-badge&logo=weightsandbiases&logoColor=black)
- Explored the effect of refined and structured prompting on a small LLM, evaluating results both qualitatively and quantitatively.
- Fine-tuned the model with Supervised Fine-Tuning (SFT) and Reinforcement Learning (GRPO) on maths word problems, finding SFT alone outperformed SFT+GRPO by 2% on the reasoning benchmark.
-->

[**Text-to-SQL Agent**](https://github.com/farhaan-mukarram/spider-text-to-sql-agent)

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![LANGGRAPH](https://img.shields.io/badge/LANGGRAPH-000000?style=for-the-badge&logo=langchain&logoColor=white) ![OLLAMA](https://img.shields.io/badge/OLLAMA-000000?style=for-the-badge&logo=ollama&logoColor=white) ![SQLITE](https://img.shields.io/badge/SQLITE-07A594?style=for-the-badge&logo=sqlite&logoColor=white)
- Built a LangGraph agent with tool calling that inspects SQLite schemas, generates SQL, and validates queries via an SQL expert node, running locally on Gemma-4-E4B via Ollama.
- Evaluated the agent on the Spider text-to-SQL benchmark, achieving 64.1% accuracy on 1,000+ queries across 20 databases.

[**Mini Wikipedia RAG**](https://github.com/farhaan-mukarram/rag-mini-wikipedia)

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![CHROMADB](https://img.shields.io/badge/CHROMA-FF6446?style=for-the-badge) ![TRANSFORMERS](https://img.shields.io/badge/TRANSFORMERS-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
- Built a retrieval-augmented generation (RAG) question-answering pipeline on a public mini Wikipedia dataset (918 questions) using Chroma dense retrieval (all-MiniLM-L6-v2 embeddings, top-5) with Qwen3-4B as the generator.
- Raised LLM-judged accuracy by 33 percentage points (47.4% to 80.2%) over a non-retrieval baseline under deterministic decoding, with answers graded by a separate LLM (Gemma-4-E4B).
- Analysed and categorised 50 randomly sampled failures into retrieval errors, generation errors, annotation errors, vague questions and judge errors, and evaluated cross-encoder reranking (ms-marco-MiniLM-L6-v2, top-10 to top-5), which gave no significant gain (80.0% vs 80.2%).

[**AI Support Ticket Classifier**](https://github.com/farhaan-mukarram/ai-support-ticket-classifier)

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![FASTAPI](https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![OLLAMA](https://img.shields.io/badge/OLLAMA-000000?style=for-the-badge&logo=ollama&logoColor=white) ![SQLITE](https://img.shields.io/badge/SQLITE-07A594?style=for-the-badge&logo=sqlite&logoColor=white)
- Benchmarked zero-shot Natural Language Inference (BART) against LLM-based classification (Qwen 2B) for customer support tickets, across 20+ intent categories on 1,000 tickets from a public dataset.
- The LLM more than doubled F1 (0.72 vs 0.33) at a modest latency cost (329ms vs 221ms).
- Built a FastAPI service around the LLM classifier with Pydantic-validated structured outputs, SQLite persistence and Slack alerts for tickets that need human review.

[**AI-powered Walking Tour**](https://github.com/farhaan-mukarram/edinguide-ai)

![REACT](https://img.shields.io/badge/REACT-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![NEXT.JS](https://img.shields.io/badge/NEXT.JS-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![TYPESCRIPT](https://img.shields.io/badge/TYPESCRIPT-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![TAILWINDCSS](https://img.shields.io/badge/TAILWINDCSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white) ![VERCEL](https://img.shields.io/badge/VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)
- Designed and built an AI-powered personalised walking tour generator for Edinburgh from scratch, focusing on a clean interface for real-time exploration.
- Developed the entire frontend using React and TypeScript, paying close attention to layout, responsiveness and UX flow.

[**Nuclei Image Patch Classification**](https://github.com/farhaan-mukarram/nuclei-classification)

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![PYTORCH](https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![OPENCV](https://img.shields.io/badge/OPENCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![NUMPY](https://img.shields.io/badge/NUMPY-013243?style=for-the-badge&logo=numpy&logoColor=white)
- Developed a VGGNet-inspired Convolutional Neural Network (CNN) to classify image patches, improving baseline accuracy by 4%.
- Applied data augmentation, including rotation, normalisation, flipping and colour jitter, to improve generalisation and reduce overfitting.

---

## Technical Skills
### AI/Machine Learning

<table>
  <tr>
    <td align="center"><a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue" alt="python logo" /></a></td>
    <td align="center"><a href="https://pytorch.org/"><img src="https://img.shields.io/badge/pytorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="pytorch logo" /></a></td>
    <td align="center"><a href="https://huggingface.co/docs/transformers/index"><img src="https://img.shields.io/badge/transformers-FFD21E?style=for-the-badge&logo=huggingface&color=gray" alt="huggingface logo" /></a></td>
    <td align="center"><a href="https://scikit-learn.org/stable/index.html"><img src="https://img.shields.io/badge/Sklearn-F7931E?style=for-the-badge&logo=scikitlearn&color=blue" alt="sklearn logo" /></a></td>
    <td align="center"><a href="https://numpy.org/"><img src="https://img.shields.io/badge/Numpy-013243?style=for-the-badge&logo=numpy" alt="numpy logo" /></a></td>
    <td align="center"><a href="https://pandas.pydata.org/"><img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas" alt="pandas logo" /></a></td>
    <td align="center"><a href="https://opencv.org/"><img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv" alt="opencv logo" /></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.langchain.com/langgraph"><img src="https://img.shields.io/badge/LangGraph-000000?style=for-the-badge&logo=langchain&logoColor=white" alt="langgraph logo" /></a></td>
    <td align="center"><a href="https://www.langchain.com/"><img src="https://img.shields.io/badge/LangChain-000000?style=for-the-badge&logo=langchain&logoColor=white" alt="langchain logo" /></a></td>
    <td align="center"><a href="https://ollama.com/"><img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="ollama logo" /></a></td>
  </tr>
</table>

### Software Engineering
#### Front-end
<table>
  <tr>
    <td align="center"><a href="https://reactjs.org/"><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="react logo" /></a></td>
    <td align="center"><a href="https://nextjs.org/"><img src="https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="nextjs logo" /></a></td>
    <td align="center"><a href="https://astro.build/"><img src="https://img.shields.io/badge/astro-%23FF5D01.svg?style=for-the-badge&logo=astro&logoColor=ffffff" alt="astro logo" /></a></td>
    <td align="center"><a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="typescript logo" /></a></td>
    <td align="center"><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="javascript logo" /></a></td>
    <td align="center"><a href="https://react-redux.js.org/"><img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white" alt="redux logo" /></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="tailwind logo" /></a></td>
    <td align="center"><a href="https://mui.com/"><img src="https://img.shields.io/badge/Material%20UI-007FFF?style=for-the-badge&logo=mui&logoColor=white" alt="material ui logo" /></a></td>
    <td align="center"><a href="https://sass-lang.com/"><img src="https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white" alt="sass logo" /></a></td>
    <td align="center"><a href="https://developer.mozilla.org/en-US/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="html5 logo" /></a></td>
    <td align="center"><a href="https://developer.mozilla.org/en-US/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="css3 logo" /></a></td>
  </tr>
</table>

#### Back-end
<table>
  <tr>
    <td align="center"><a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="fastapi logo" /></a></td>
    <td align="center"><a href="https://docs.pydantic.dev/"><img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="pydantic logo" /></a></td>
    <td align="center"><a href="https://www.sqlite.org/"><img src="https://img.shields.io/badge/SQLite-07A594?style=for-the-badge&logo=sqlite&logoColor=white" alt="sqlite logo" /></a></td>
    <td align="center"><a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" alt="mysql logo" /></a></td>
    <td align="center"><a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="docker logo" /></a></td>
  </tr>
</table>
