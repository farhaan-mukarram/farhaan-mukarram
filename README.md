# Farhaan Mukarram
**AI Engineer | Software Engineer**

Software Engineer with 3+ years of experience in building and delivering scalable software solutions across the full development lifecycle. Experienced in developing production applications, integrating APIs, and collaborating with cross-functional teams to translate complex business requirements into reliable software.

Recently completed an MSc in AI, gaining practical experience in building LLM-powered applications, fine-tuning transformer models, evaluating AI systems, and developing machine learning solutions using Python and modern AI frameworks. Interested in working at the intersection of AI and software engineering, building reliable and useful AI-powered software and systems.

---

## Projects

<!-- ### AI & Machine Learning Research -->
<!-- 
**Fine-grained Video Understanding in VLMs (Master's Dissertation)**  
![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![PYTORCH](https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![OPENCV](https://img.shields.io/badge/OPENCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![TRANSFORMERS](https://img.shields.io/badge/TRANSFORMERS-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
- Undertook a study to explore the limitations of Vision-Language Models (VLMs) for video understanding, focusing on action frequency and event sequencing.
- Created a custom dataset of 600 videos by sampling from publicly available datasets and implemented a frame extraction pipeline to save frames to local storage.
- Performed ablation studies to optimize the balance between model size and frame sampling frequency for production efficiency.

**Mathematical Reasoning in LLMs**  
![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![PYTORCH](https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![TRANSFORMERS](https://img.shields.io/badge/TRANSFORMERS-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![WEIGHTS & BIASES](https://img.shields.io/badge/WEIGHTS%20%26%20BIASES-FF69B4?style=for-the-badge)
- Explored the effect of refined and structured prompting on model performance for a small LLM, evaluating results both qualitatively and quantitatively.
- Fine-tuned models using Supervised Fine-Tuning (SFT) and Reinforcement Learning (GRPO) on maths word problems; observed that SFT alone outperformed SFT+GRPO by 2% on the reasoning benchmark. -->


**Text-to-SQL Agent**

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![LANGGRAPH](https://img.shields.io/badge/LangGraph-000000?style=for-the-badge&logo=langchain&logoColor=white) ![OLLAMA](https://img.shields.io/badge/OLLAMA-000000?style=for-the-badge&logo=ollama&logoColor=white) ![SQLITE](https://img.shields.io/badge/SQLITE-07A594?style=for-the-badge&logo=sqlite&logoColor=white)
- Built a LangGraph agent with tool calling that inspects SQLite schemas, generates SQL, and validates queries via an SQL expert node, running locally on Gemma-4-E4B via Ollama.
- Evaluated the agent on a the spider text-to-SQL benchmark, obtaining an accuracy of 64.1\% on 1000+ queries and 20 databases.

**Mini Wikipedia RAG**

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![CHROMADB](https://img.shields.io/badge/Chroma-FF6446?style=for-the-badge)![TRANSFORMERS](https://img.shields.io/badge/transformers-FFD21E?style=for-the-badge&logo=huggingface&color=gray)
- Built a retrieval-augmented generation (RAG) question-answering pipeline on a public mini Wikipedia dataset (918 questions) using Chroma dense retrieval (all-MiniLM-L6-v2 embeddings, top-5) with Qwen3-4B as the generator.
- Raised LLM-judged accuracy by 33 percentage points (47.4% to 80.2%) over a non-retrieval baseline under deterministic decoding, with answers graded by a separate LLM (Gemma-4-E4B).
- Analysed and categorised 50 randomly sampled failures into retrieval errors, generation errors, annotation errors, vague questions and judge errors, and evaluated cross-encoder reranking (ms-marco-MiniLM-L6-v2, top-10 to top-5), which gave no significant gain (80.0% vs 80.2%).



**AI Support Intent Classifier**

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![FASTAPI](https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![OLLAMA](https://img.shields.io/badge/OLLAMA-000000?style=for-the-badge&logo=ollama&logoColor=white) ![SQLITE](https://img.shields.io/badge/SQLITE-07A594?style=for-the-badge&logo=sqlite&logoColor=white)
- Benchmarked and compared two different approaches for intent classification for customer support tickets: zero-shot Natural Language Inference (BART) vs. LLM-based classification (Qwen 2B) across 20+ intent categories on 1,000 tickets, which were sampled from a publicly available dataset, comparing F1 scores (0.72 for the LLM vs. 0.33 for the NLI model) and latency (329ms for the LLM vs. 221ms for the NLI model).
- Built a FastAPI service around an LLM-based intent classifier with a Pythonic backend for structured output.
- Implemented SQLite persistence and utilized the Slack API to provide structured notifications.

**AI-powered Walking Tour**  

![REACT](https://img.shields.io/badge/REACT-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![NEXT.JS](https://img.shields.io/badge/NEXT.JS-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![TYPESCRIPT](https://img.shields.io/badge/TYPESCRIPT-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![TAILWINDCSS](https://img.shields.io/badge/TAILWINDCSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white) ![VERCEL](https://img.shields.io/badge/VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)
- Designed and built an AI-powered personalized city walking tour generator for Edinburgh from scratch, focusing on a unique user interface for real-time exploration.
- Developed the entire frontend using HTML, CSS, React, and TypeScript, paying close attention to layout, responsiveness, and UX flow.



**Nuclei Image Patch Classification**  

![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![PYTORCH](https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![OPENCV](https://img.shields.io/badge/OPENCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) ![NUMPY](https://img.shields.io/badge/NUMPY-013243?style=for-the-badge&logo=numpy&logoColor=white)
- Developed a VGGNet-inspired Convolutional Neural Network (CNN) to classify image patches, achieving a 4% improvement in baseline accuracy.
- Applied data augmentation techniques, including rotation, normalization, image flipping, and color jitter, to enhance model generalization and minimize overfitting.

---

<!-- ### Software Engineering -->





<!-- **Rail Delay Prediction for Scotland**  
![PYTHON](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue) ![PANDAS](https://img.shields.io/badge/PANDAS-150458?style=for-the-badge&logo=pandas&logoColor=white) ![BEAUTIFULSOUP](https://img.shields.io/badge/BEAUTIFULSOUP-07E008?style=for-the-badge) ![XGBOOST](https://img.shields.io/badge/XGBOOST-20B2T9?style=for-the-badge) ![LSTM](https://img.shields.io/badge/LSTM-FF69B4?style=for-the-badge)
- Parsed weather station data from an HTML webpage into a structured format and fetched data from a public weather API.
- Applied geospatial distance calculations to build the training dataset for rail delay predictive models using XGBoost and LSTM. -->

---

## Technical Skills
### AI/Machine Learning

<table>
  <tr>
    <td align="center">
      <a href="https://www.python.org/">
        <img src="https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue" alt="python logo" />
      </a>
    </td>
    <td align="center">
      <a href="https://numpy.org/">
        <img src="https://img.shields.io/badge/Numpy-013243?style=for-the-badge&logo=numpy" alt="numpy logo" />
      </a>
    </td>
    <td align="center">
      <a href="https://pandas.pydata.org/">
        <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas" alt="pandas logo" />
      </a>
    </td>
    <td align="center">
      <a href="https://scikit-learn.org/stable/index.html">
        <img src="https://img.shields.io/badge/Sklearn-F7931E?style=for-the-badge&logo=scikitlearn&color=blue" alt="sklearn logo" />
      </a>
    </td>
    <td align="center">
      <a href="https://opencv.org/">
        <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv" alt="opencv logo" />
      </a>
    </td>
    <td align="center">
      <a href="https://pytorch.org/">
        <img src="https://img.shields.io/badge/pytorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="pytorch logo" />
      </a>
    </td>
    <td align="center">
      <a href="https://huggingface.co/docs/transformers/index">
        <img src="https://img.shields.io/badge/transformers-FFD21E?style=for-the-badge&logo=huggingface&color=gray" alt="huggingface logo" />
      </a>
    </td>
  </tr>
</table>

### Software Engineering
#### Front-end
<table>
   <tr>
      <td align="center">
         <a href="https://astro.build/"> <img src="https://img.shields.io/badge/astro-%23FF5D01.svg?style=for-the-badge&logo=astro&logoColor=ffffff" alt="astro logo" /> </a>
      </td>
      <td align="center">
         <a href="https://nextjs.org/"> <img src="https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="nextjs logo" /> </a>
      </td>
      <td align="center">
         <a href="https://reactjs.org/"> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="react logo" /> </a>
      </td>
      <td align="center">
         <a href="https://react-redux.js.org/"> <img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white" alt="redux logo" /> </a>
      </td>
      <td align="center">
         <a href="https://www.typescriptlang.org/"> <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="typescript logo" /> </a>
      </td>
      <td align="center">
         <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"> <img src="https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="javascript logo" /> </a>
      </td>
   </tr>
   <tr>
      <td align="center">
         <a href="https://mui.com/"> <img src="https://img.shields.io/badge/Material%20UI-007FFF?style=for-the-badge&logo=mui&logoColor=white" alt="material ui logo" /> </a>
      </td>
      <td align="center">
         <a href="https://tailwindcss.com/"> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="tailwind logo" /> </a>
      </td>
      <td align="center">
         <a href="https://sass-lang.com/"> <img src="https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white" alt="sass logo" /> </a>
      </td>
      <td align="center">
         <a href="https://developer.mozilla.org/en-US/docs/Web/HTML"> <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="html5 logo" /> </a>
      </td>
      <td align="center">
         <a href="https://developer.mozilla.org/en-US/docs/Web/CSS"> <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="css3 logo" /> </a>
      </td>
   </tr>
</table>

#### Back-end
<table>
  <tr>     
    <td align="center">
      <a href="https://www.mysql.com/">
        <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" alt="mysql logo" />
      </a>
    </td>
  </tr>
</table>
