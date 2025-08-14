JSON Extraction with Unsloth and Phi-3-mini
This project demonstrates how to fine-tune the Phi-3-mini-4k-instruct model using the Unsloth library to perform JSON data extraction from text. The fine-tuned model is capable of parsing structured information, 
such as HTML snippets, and outputting it in a valid JSON format.

Overview
The workflow is as follows:

Setup: Install the necessary libraries, including unsloth, trl, peft, accelerate, and bitsandbytes.

Model Loading: Load the unsloth/Phi-3-mini-4k-instruct-bnb-4bit model and its tokenizer in a quantized 4-bit format to save memory.

Data Preparation: A custom dataset is loaded and formatted into a specific prompt template for training. This template clearly separates the input text from the expected JSON output.

LoRA Fine-tuning: The model is fine-tuned using LoRA (Low-Rank Adaptation) adapters. This method efficiently adapts the pre-trained model to the new task without requiring significant computational resources.

Training: The SFTTrainer from the trl library is used to manage the training process, with optimized arguments for Unsloth.

Inference: After training, the model is switched to inference mode to test its ability to extract JSON from a new input.

Export: The fine-tuned model is saved in the GGUF format, which is ideal for deployment on consumer-grade hardware and with tools like llama.cpp.

Requirements
To run this notebook, you'll need a GPU. The code uses unsloth, which is optimized for memory efficiency and speed on NVIDIA GPUs.

The key libraries can be installed with the following command:

Bash

!pip install unsloth trl peft accelerate bitsandbytes
Usage
Prepare your data: Ensure your data is in a JSON format similar to json_extraction_dataset_500.json, containing input (the text to be parsed) and output (the desired JSON).

Run the notebook: Execute the code cells in the provided notebook. This will handle the data loading, model fine-tuning, and testing.

Test the model: Modify the messages variable in the "Test the fine-tuned model" section to try different inputs.

Export the model: The last few lines of the code export the fine-tuned model into a GGUF file.

File Descriptions
json_extraction_dataset_500.json: The dataset used for training, containing 500 examples of text and their corresponding JSON outputs.

outputs/: The directory where training logs and checkpoints are saved.

gguf_model/: The directory where the final fine-tuned GGUF model is saved.

This project is a great starting point for anyone looking to build a custom large language model for structured data extraction tasks.
