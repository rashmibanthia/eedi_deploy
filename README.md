# EEDI Deploy

> **Live demo retired (Dec 2026).** The app is no longer hosted. The code is kept here if you want to run it yourself; see the requirements below.

This app is part of our solution (13th place) for the Kaggle competition [EEDI](https://www.kaggle.com/competitions/eedi-mining-misconceptions-in-mathematics/).

Our solution summary can be found here: https://www.kaggle.com/competitions/eedi-mining-misconceptions-in-mathematics/discussion/551673

To try it locally, here is a sample input:

```
{'QuestionText': "Tom and Katie are discussing the \\( 5 \\) plants with these heights:\n\\( 24 \\mathrm{~cm}, 17 \\mathrm{~cm}, 42 \\mathrm{~cm}, 26 \\mathrm{~cm}, 13 \\mathrm{~cm} \\)\nTom says if all the plants were cut in half, the range wouldn't change.\nKatie says if all the plants grew by \\( 3 \\mathrm{~cm} \\) each, the range wouldn't change.\nWho do you agree with?",

  'CorrectAnswerText': 'Only\nKatie',

  'IncorrectAnswerText': 'Both Tom and Katie',

  'SubjectName': 'Range and Interquartile Range from a List of Data',

  'ConstructName': 'Calculate the range from a list of data'}
```

Notes:

- This app deploys only the fine-tuned Qwen2.5-14B retriever (no reranker). It was hosted on [Modal](https://modal.com/), first on an A10G GPU and later on an A100.
- Deployed using React / FastAPI / Modal for Deployment.
- Most of the frontend is developed using [Cursor](https://cursor.com/)
- Inference is here - `src/eedi_api_service/inference/model_inf.py`


---

To run this following data/models are required:

(1) Lora Adapter fine tuned for Qwen 2.5 14B Instruct Model - Embedding Model

(2) Misconceptions Embeddings from the same fine tuned model

(3) Qwen 2.5 14B Instruct Model - Can be downloaded from [Hugging Face](https://huggingface.co/Qwen/Qwen2.5-14B-Instruct)

(4) Misconception Mapping - Provided by Kaggle - https://www.kaggle.com/competitions/eedi-mining-misconceptions-in-mathematics/data?select=misconception_mapping.csv

(5) `train_formatted.csv` - A sample of this file is provided in `deploy_assets/train_formatted_sample.csv`

---
If you have any questions, please feel free to [reach out](https://www.kaggle.com/rashmibanthia) !



