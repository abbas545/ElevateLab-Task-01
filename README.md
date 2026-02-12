# ElevateLab-Task-01
Task 01  Data Cleaning and preprocessing 
import pandas as pd
import os
print("Current Folder:", os.getcwd())

df = pd.read_csv("C:/Users/hp/Downloads/cybersecurity.csv")

print("\nFirst 5 Rows:")
print(df.head())

print("\nDataset Info:")
print(df.info())

print("\nMissing Values Before Cleaning:")
print(df.isnull().sum())

df = df.drop_duplicates()

df.columns = df.columns.str.lower().str.replace(" ", "_")
for col in df.select_dtypes(include=['float64', 'int64']).columns:
    df[col] = df[col].fillna(df[col].mean())

for col in df.select_dtypes(include=['object']).columns:
    df[col] = df[col].fillna("unknown")

for col in df.columns:
    if "date" in col or "time" in col:
        df[col] = pd.to_datetime(df[col], errors="coerce")

print("\nMissing Values After Cleaning:")
print(df.isnull().sum())

df.to_csv("cleaned_cybersecurity_dataset.csv", index=False)
print("\n Cleaned dataset saved successfully!")

print("\nDataset Shape:", df.shape)
print("Duplicate Rows:", df.duplicated().sum())
