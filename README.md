# Financial Transactions ETL using Parallel Programming

## Project Overview

This project implements an ETL pipeline to process financial transaction data efficiently using parallel programming techniques.

The goal of the project is to extract large financial datasets, transform the data by cleaning and organizing it, and then load the processed data into a structured output for analysis.

To improve performance and reduce processing time, the project uses parallel processing with multithreading to handle large volumes of transaction records simultaneously.

---

## What is ETL?

ETL stands for:

- **Extract**: Collecting data from a source such as a CSV file or database.
- **Transform**: Cleaning, filtering, and processing the data.
- **Load**: Saving the processed data into a new dataset or database.

This pipeline is widely used in financial systems and data engineering.

---

## Project Objectives

- Process large financial transaction datasets.
- Apply data cleaning and transformation techniques.
- Use parallel programming to improve performance.
- Demonstrate how ETL pipelines work in real-world financial systems.

---

## Dataset Structure

Each transaction record may include fields such as:

- Transaction ID
- User ID
- Transaction Amount
- Transaction Date
- Payment Method
- Transaction Status


---

## ETL Pipeline Steps

### 1. Extract

- Read financial transaction data from a CSV file.
- Load the dataset into the program for processing.

### 2. Transform

Data transformation includes:

- Removing missing values
- Removing duplicate transactions
- Standardizing date formats
- Categorizing transactions based on amount
- Detecting suspicious or large transactions

### 3. Load

- Save the cleaned and processed data.
- Output can be stored in:
  - A new CSV file
  - A database
  - A data warehouse

---

## Parallel Processing

To improve performance, the dataset is divided into multiple chunks.

Each chunk is processed by a separate thread.



