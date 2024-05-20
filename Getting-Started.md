### Installation

The source code is currently hosted on GitHub at: [llminspector]()

```python
pip install notebook==5.2.2
pip install git+https://github.com/michelin/LLMInspector.git
```

The list of changes to LLMInspector between each release can be found [here]().
### Usage

```python
from llm_inspector.llminspector import llminspector
import pandas as pd

obj = llminspector(config_path=<path-to-cofig.ini>, env_path=<path-to-.env>)
obj.alignment() # It reads the golden dataset and saves a excel file with all the perturbations and augmentations applied.
obj.adversarial() # It reads the adversarial dataset provided and helps filter only the capabilities that are mentioned in the config
obj.rag_testset_gen() # It reads all the documents in the documents directory provided in the config and create a test questions and ground truth, using LLM.
obj.rag_evaluate() # It read the excel that has the question, ground truth, actual answer and context provided by RAG and evaluates it based on retrieval and generation metrics.
df = pd.read_excel(<path-to-input-csv>)
obj.evaluate(df) # It takes in data frame that has the questions, ground truth and answer and perform accuracy testing, sentiment analysis, emotion analysis, PII detection and much more.
```