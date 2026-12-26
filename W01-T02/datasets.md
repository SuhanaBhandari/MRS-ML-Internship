datasets_content = """# Related Datasets

Here are two free, open-license datasets related to maritime passenger demographics and historical survival analysis:

1. **Titanic Extended Dataset (Kaggle)**
   * **Description**: An extended version of the classic Titanic dataset including coordinates, lifeboats, and detailed passenger origins.
   * **Source Link**: [Titanic Extended Dataset on Kaggle](https://www.kaggle.com/datasets/pavlofesenko/titanic-extended)
   * **License Link**: [Community Data License Agreement - Sharing - Version 1.0 (CDLA-Sharing-1.0)](https://cdla.dev/sharing-1-0/)

2. **Passenger List of the Steamship Lusitania (1915)**
   * **Description**: Historical passenger list and survival demographics of the RMS Lusitania, useful for comparative historical analysis of shipwreck disaster behavior.
   * **Source Link**: [RMS Lusitania Passenger List on GitHub](https://github.com/jldbc/lusitania-passenger-list-dataset)
   * **License Link**: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
"""

with open('datasets.md', 'w') as f:
    f.write(datasets_content)

print("datasets.md created successfully!")
