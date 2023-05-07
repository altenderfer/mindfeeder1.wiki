
![Mindfeeder 1](https://mindfeederllc.com/mindfeeder1.png)


# Mindfeeder-1 OpenAI (Instruction Output) Generator - Wiki

## Overview

This Python script generates instruction and output pairs based on a given text using OpenAI's GPT-3.5-turbo model. It takes an input file containing text, processes it, and generates a JSON file containing instruction and output pairs. This is useful for creating datasets for AI training and testing purposes.

## Requirements

Python 3.x
openai Python library
To install the openai library, run:

```
pip install openai
```

## Usage

Obtain an API key for OpenAI [here](https://beta.openai.com/signup/).
Replace your_api_key in the script with your actual API key.
Prepare your input text file and save it as input.txt (or any other name you prefer).

Run the script using the command:

```
python mindfeeder1-open-ai-gen.py --apikey=your_api_key --model=gpt-3.5-turbo --input=input.txt --max_words=300 --output=output.json --num_instructions=12 --start_index=0 --max_workers=3 --prompt_input="" --filter=true --save_input=true

```

## Command Line Arguments

```
--apikey: Your OpenAI API key.
--model: The name of the OpenAI model (default: "gpt-3.5-turbo").
--input: The input text file (default: "input.txt").
--max_words: The maximum number of words allowed in a single input text chunk (default: 300).
--output: The output JSON file (default: "output.json").
--num_instructions: The number of instruction and output pairs to generate for each input text chunk (default: 12).
--start_index: The index at which to start processing the input text chunks (default: 0).
--max_workers: The maximum number of worker threads to use for parallel processing (default: 3).
--prompt_input: Additional text to include in the prompt for the model (default: "").
--filter: Whether to filter out instruction and output pairs containing certain keywords (default: true).
--save_input: Whether to save the input text chunk along with the generated instruction and output pairs in the output JSON file (default: true).
```

## Example

Assuming you have a text file named input.txt, the following command will generate instruction and output pairs and save them in a JSON file named output.json:

```
python mindfeeder1-open-ai-gen.py --apikey=your_api_key --input=input.txt
```

## Output

The output JSON file will contain an array of objects, each having the following structure:

```
{
  "instruction": "Generated instruction based on the input text",
  "input": "Input text chunk used to generate the instruction and output (only included if save_input is set to true)",
  "output": "Generated output based on the input text and instruction"
}
```

## Text Chunking Process

The text chunking process in this script is designed to handle large input text files by dividing them into smaller sections, ensuring that each section stays within the token limit of the OpenAI model. The main goal is to create manageable text chunks that can be processed independently, allowing the model to generate instruction and output pairs based on each chunk.

### Steps of the text chunking process:

- (1) The script first estimates the maximum number of characters allowed in a single text chunk based on the average number of tokens per word. The --max_words parameter is used to define the maximum number of words allowed in a single chunk.

- (2) The script attempts to split the input text using different levels of section breaks (\n\n\n, \n\n, and \n). The idea is to preserve the structure of the input text while creating chunks that meet the token limit of the model.

- (3) For each section break level, the script iterates through the sections and maintains a current chunk and a word count. It checks if adding the current section will exceed the --max_words limit.

- (3-a) If adding the section would exceed the limit, the script adds the current chunk to the list of chunks, resets the current chunk and word count, and starts a new chunk with the current section.

- (3-b) If adding the section would not exceed the limit, the script appends the current section to the current chunk and updates the word count.

- (4) The script checks if the resulting chunks do not exceed the --max_words limit. If the chunks meet the limit, the process stops; otherwise, it moves to the next level of section breaks and repeats the process.

- (5) Once the text has been split into chunks, each chunk is passed to the model for generating instruction and output pairs.

By dividing the input text into smaller chunks, the script ensures that the OpenAI model can process the text efficiently without exceeding the token limit. This is particularly important when working with large input text files or when using models with lower token limits.


# Frequently Asked Questions (FAQs)

### What is the purpose of this script?

This script is designed to generate instruction and output pairs based on a given input text using OpenAI's GPT-3.5-turbo model. It's useful for creating datasets for AI training and testing purposes, as well as generating question and answer pairs for various applications.

### How can I adjust the number of instruction and output pairs generated?

You can adjust the number of instruction and output pairs generated by modifying the ```--num_instructions``` command line argument. For example, to generate 20 pairs, use the following command:

```
python mindfeeder1-open-ai-gen.py --apikey=your_api_key --input=input.txt --num_instructions=20
```

### Can I use other OpenAI models with this script?

Yes, you can use other OpenAI models by changing the ```--model``` command line argument. However, the script has been optimized for the GPT-3.5-turbo model, and using other models may produce unexpected results. However, all chat completetion models are supposed below:


```--model gpt-3.5-turbo``` (8,192 max tokens)

```--model gpt-4``` (8,192 max tokens)

```--model gpt-4-32k``` (32,768 max tokens)


### Can I process a large input text file?

Yes, the script can process large input text files by splitting the text into smaller chunks based on the ```--max_words``` parameter. Each chunk will be processed separately, and the generated instruction and output pairs will be combined in the output JSON file.

### What does the --filter command line argument do?

The ```--filter``` argument enables or disables the filtering of generated instruction and output pairs based on certain keywords. By default, this is set to true, meaning that pairs containing specified keywords or phrases will be excluded from the output. Set this argument to false if you want to include all generated pairs, regardless of their content.

### How do I include the input text chunk in the output JSON file?

By default, the input text chunk is included in the output JSON file. If you want to exclude the input text chunk, set the ```--save_input``` command line argument to false:

```
python mindfeeder1-open-ai-gen.py --apikey=your_api_key --input=input.txt --save_input=false
```

### How can I improve the quality of the generated instruction and output pairs?

You can try adjusting the ```--prompt_input``` command line argument to provide additional context or guidance for the model. This may help in generating more relevant and accurate instruction and output pairs. See the sample below:

```
python mindfeeder1-open-ai-gen.py --apikey=your_api_key --input=input.txt --prompt_input "Be very detailed with your responses and use bullet points in necessary to organize the outputs."
```

