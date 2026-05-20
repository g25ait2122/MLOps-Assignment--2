# Hugging Face Fine-Tuning & MLOps Pipeline

This project demonstrates a complete MLOps workflow by fine-tuning a pre-trained DistilBERT language model to classify Goodreads book reviews into 8 different genres. The entire training pipeline was operationalized using Kaggle's free GPU resources, with secure credential management via Kaggle Secrets. All training metrics, hyperparameters, and evaluation reports were actively tracked and versioned using Weights & Biases (W&B). Finally, the trained model weights and tokenizer were deployed as a public endpoint on the Hugging Face Hub.

### Setup Instructions
1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/g25ait2122/MLOps-Assignment--2
   cd MLOps-Assignment--2
   pip3 install -r requirements.txt
   ```
2. **Run on Kaggle (Recommended):**
   * Download the `.ipynb` notebook from this repository.
   * Go to [Kaggle](https://www.kaggle.com/) -> Notebooks -> New Notebook -> File -> **Import Notebook**.
   * In the Kaggle notebook settings, set the **Accelerator to GPU T4 x2** and turn **Internet ON**.
   * Go to Add-ons -> Secrets and add your `WANDB_API_KEY` and `HF_TOKEN`. Check the "Attach to notebook" box for both.
   * Run all cells sequentially.

### Training Platform
- **Platform:** Kaggle Notebook (GPU T4 x2)
- **Kaggle Notebook Link:** [View Public Notebook](https://www.kaggle.com/code/vaibhavg25ait2122/a2-mlops-g25ait2122)

## Results
 
| Metric    | Score  |
|-----------|--------|
| Accuracy  | 0.6025 |
| F1 Score  | 0.6058 |
| Eval Loss | 2.3825 |

### Project Links
- **Kaggle Notebook:** https://www.kaggle.com/code/vaibhavg25ait2122/a2-mlops-g25ait2122
- **Hugging Face model:** https://huggingface.co/VaibhavG25AIT2122/distilbert-goodreads-genres
- **W&B dashboard:** https://wandb.ai/g25ait2122-iit-jodhpur/mlops-assignment2?nw=nwuserg25ait2122

