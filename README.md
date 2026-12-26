<p align="center">
  <a href="https://datafusion.dawidolko.pl/"><img src="docs/readme/banner.webp" alt="DataFusion: a histogram and a statistics table from the application" width="100%"></a>
</p>

<p align="center">
  <img src="src/assets/logo.svg" width="96" alt="DataFusion logo">
</p>

# DataFusion-App-Python

> 🚀 **Data Analysis GUI Application** - Load, explore, clean, transform and plot datasets with Python and FreeSimpleGUI, without writing code

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FreeSimpleGUI](https://img.shields.io/badge/FreeSimpleGUI-desktop-5A9FD4)
![pandas](https://img.shields.io/badge/pandas-2.0%2B-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E?logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8%2B-11557C?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**Project page:** [datafusion.dawidolko.pl](https://datafusion.dawidolko.pl/) · **Documentation:** [DOCX](docs/Documentation.docx) (in Polish)

## 📋 Description

Welcome to the **DataFusion App** repository! This user-friendly Python GUI application provides a comprehensive environment for real-world data analysis and for preparing data for machine learning. The application processes two distinct datasets: the UCI Adult Income dataset and the UCI Chronic Kidney Disease dataset, offering users powerful tools for data exploration, cleaning, transformation, statistical analysis, and visualization. Every operation runs on a working copy, and one button puts the original data back.

Built with FreeSimpleGUI (the open continuation of PySimpleGUI, which the first version used) for an intuitive interface and leveraging industry-standard libraries like Pandas, NumPy, SciPy, Scikit-learn, and Matplotlib, this project demonstrates best practices in data science workflows, and GUI development. Perfect for learning data analysis, data preparation, and building interactive data science applications.

## 📁 Repository Structure

```
DataFusion-App-Python/
├── 📁 database/                          # Raw datasets
│   ├── 📊 adult/                         # UCI Adult Income Dataset: data, test split, column names
│   ├── 📊 chronic/                       # UCI Chronic Kidney Disease Dataset: CSV, ARFF and info file
│   └── 📖 README.md                      # Dataset documentation
├── 📁 docs/                              # Project documentation
│   ├── 📝 Documentation.docx             # Detailed project documentation
│   ├── 🔬 Description_problems.docx      # Description of the datasets and their problems
│   ├── 📚 Tasks.pdf                      # Project requirements
│   └── 📖 README.md                      # What the documents contain
├── 📁 src/                               # Application source code
│   ├── 🎯 main.py                        # The whole application: window, tabs, statistics,
│   │                                     # cleaning, encoding, scaling and charts
│   ├── 🖼️ assets/                        # Application assets
│   │   ├── screen-app.png                # Application screenshot
│   │   └── logo.png, *.png               # Logo and the other screenshots
│   └── 📋 requirements.txt               # Python dependencies
├── 📁 .tools/docker/                     # Docker setup
├── 📄 LICENSE                            # MIT License
└── 📖 README.md                          # Project documentation
```

The remaining folders (`_layouts`, `_includes`, `assets`, `a11y`) belong to the project page.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/dawidolko/DataFusion-App-Python.git
cd DataFusion-App-Python
```

### 2. Create Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Linux/macOS:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
# Install required packages
pip install -r src/requirements.txt
```

### 4. Start the Application

```bash
# Run the main application from its own folder,
# because it reads the logo and the datasets from relative paths
cd src
python main.py
```

- The GUI application will launch automatically; **Go to data** opens the first working tab
- A Docker setup is described in [.tools/docker](.tools/docker/README.md) (in Polish)

## ⚙️ System Requirements

### **Essential Tools:**

- **Python** (version 3.10 or higher) with Tkinter
- **pip** package manager
- **Virtual environment** (venv or virtualenv)
- **Git** for version control

### **Development Environment:**

- **Code Editor** (VS Code, PyCharm, Sublime Text)
- **Python Debugger** for development
- **Jupyter Notebook** (optional, for data exploration)

### **Required Python Libraries:**

- **FreeSimpleGUI** - GUI framework
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Scaling of the features
- **Matplotlib** - Data visualization
- **SciPy** - Skewness and kurtosis
- **Pillow** - Icons

### **Recommended Tools:**

- **Git** for version control
- **Python Linter** (pylint, flake8)
- **Black** for code formatting
- **pytest** for testing

## ✨ Key Features

### **🖥️ Interactive GUI Interface**

- Simple and intuitive FreeSimpleGUI-based interface
- Perform complex data operations without coding
- User-friendly navigation in five tabs: Creators & Info, Data & Stats, Replacement & Subtable, Scaling & Visualization, Data Cleaning & Transformation
- Result windows and messages after every operation
- **Restore Original Data** undoes every change without reloading the file

### **📊 Data Extraction and Transformation**

- Load one of the two predefined datasets or your own CSV file, and save the result to CSV
- Handle missing data with multiple strategies (remove rows, fill with the mean, median or mode)
- Remove duplicate rows
- Extract a sub-table by rows and columns, keeping or removing the selection
- Replace one value or all values in a column
- Data normalization and standardization of selected columns (`MinMaxScaler`, `StandardScaler`)
- Encode categorical variables (one-hot, binary, and target encoding)
- Feature creation: a symbolic age category for the Adult dataset
- Data type conversion and validation

### **📈 Statistical Analysis**

- Calculate descriptive statistics (minimum, maximum, mean, median, mode, standard deviation, variance)
- Skewness and kurtosis of every numeric column
- Value counts and the most frequent value of every categorical column
- Correlation matrix generation, Pearson and Spearman side by side
- Quartiles and outliers shown on the box plot

### **📊 Data Visualization**

- **Histograms** - Distribution visualization
- **Box Plots** - Statistical summary visualization
- **Pie Charts** - Shares of categories
- **Bar Charts** - Categorical data comparison
- **Line Graphs** - Trend analysis
- Plot customization: title, value labels, label size, grid lines, and five colour themes
- Export visualizations to image files

### **🔧 Code Organization**

- One function per operation (`compute_statistics`, `handle_missing_values`, `scale_columns` and so on)
- Data functions take and return a data frame, so they can be used without the window
- Easy to maintain and extend

### **📚 Educational Focus**

- Ideal for learning data science workflows
- Real-world dataset examples
- The preparation part of an analysis pipeline, from the raw file to clean features
- Documented best practices
- Step-by-step guided processes

## 🛠️ Technologies Used

- **Python 3.10+** - Core programming language
- **FreeSimpleGUI** - GUI framework for desktop applications
- **Pandas** - Data manipulation and analysis library
- **NumPy** - Fundamental package for numerical computing
- **Scikit-learn** - `StandardScaler` and `MinMaxScaler`
- **Matplotlib** - Comprehensive plotting library
- **SciPy** - Scientific computing tools
- **Pillow** - Image support

## 📚 Datasets

### **UCI Adult Income Dataset**

Demographic and employment data for income classification tasks:

- **Purpose:** Predict whether income exceeds $50K/year
- **Features:** Age, workclass, education, occupation, hours per week, etc.
- **Target:** Binary classification (>50K, <=50K)
- **Records:** 48,842 entries (32,561 of them in `adult.data`, the file the application opens)

### **UCI Chronic Kidney Disease Dataset**

Medical parameters for diagnosing chronic kidney disease:

- **Purpose:** Binary classification of kidney disease presence
- **Features:** Blood pressure, specific gravity, albumin, blood glucose, etc.
- **Target:** CKD or not CKD
- **Records:** 400 medical cases

Both datasets are included in the `database/` directory with their original description files.

## 📖 Usage Guide

### **1. Loading Data**

Launch the application, press **Go to data** and choose the source in the **Data & Stats** tab, then press **Load Data**:

- Adult Income Dataset
- Chronic Kidney Disease Dataset
- Custom CSV file

### **2. Data Exploration**

Use the data exploration tools to:

- View dataset summary and statistics
- Explore data distributions on the charts
- Analyze feature correlations

### **3. Data Preprocessing**

Apply preprocessing operations:

- Handle missing values (remove, or fill with the mean, median or mode)
- Remove duplicates
- Normalize or standardize features
- Encode categorical variables
- Replace values and cut out sub-tables
- Save the result after every step

### **4. Statistical Analysis**

Generate statistical insights:

- Calculate descriptive statistics
- Create correlation matrices
- Read skewness and kurtosis of the distribution
- Identify outliers on the box plot

### **5. Visualization**

Create insightful visualizations:

- Generate various plot types
- Customize appearance
- Export to image files
- Compare multiple features one after another

## 🖼️ Application Screenshots

[<img src="src/assets/screen-app.png" width="80%" alt="Start screen of DataFusion with the logo, the authors and the Go to data button"/>](src/assets/screen-app.png)

| The main view                                       | Descriptive statistics                               |
| --------------------------------------------------- | ---------------------------------------------------- |
| ![The DataFusion main window with a loaded dataset](src/assets/main_view.png) | ![Descriptive statistics for the loaded frame](src/assets/data_stats.png) |

| Cleaning and transformation                          | Correlation matrices                                 |
| ---------------------------------------------------- | ---------------------------------------------------- |
| ![Missing values, duplicates and encoding controls](src/assets/data_cleaning_transformation.png) | ![Pearson and Spearman side by side](src/assets/correlation_results.png) |

| Charts                                               | Scaling results                                      |
| ---------------------------------------------------- | ---------------------------------------------------- |
| ![Histogram, box plot and the other chart types](src/assets/data_visualizations.png) | ![Columns after standard and min-max scaling](src/assets/scaling_results.png) |

| Sub-table | Missing values |
| --------- | -------------- |
| ![Window with the rows and columns extracted from the Adult dataset](src/assets/subtable_results.png) | ![Kidney disease data after the rows with missing values were removed](src/assets/mising_value_table.png) |

| Replacement and sub-table tab | Histogram |
| ----------------------------- | --------- |
| ![Tab for extracting sub-tables and replacing values](src/assets/replacement_subtable.png) | ![Histogram of the scaled age column with value labels](src/assets/charts.png) |

## 🎬 Demo

<p align="center">
  <img src="docs/readme/demo.webp" alt="A short scroll through the project page of DataFusion" width="80%">
</p>

## 🤖 Machine Learning: Ideas for Further Development

The application ends where modelling begins: it prepares the data for a model. The early versions from April 2025 also contained logistic regression, K-Means clustering and a correlation heatmap; they were left out of the final version. These algorithms fit the two bundled datasets and are the natural next step:

#### **Classification Models:**

- **Decision Trees** - Rule-based classification
- **k-Nearest Neighbors (k-NN)** - Instance-based learning
- **Logistic Regression** - Probabilistic classification
- Model evaluation with accuracy, precision, recall, F1-score
- Confusion matrix visualization

#### **Clustering:**

- **K-Means Clustering** - Unsupervised grouping
- Elbow method for optimal cluster selection
- Cluster visualization and analysis
- Silhouette score evaluation

#### **Association Rules:**

- **Apriori Algorithm** - Pattern discovery
- Frequent itemset mining
- Rule generation with confidence and support
- Market basket analysis

## 🤝 Contributing

Contributions are highly welcomed! Here's how you can help:

- 🐛 **Report bugs** - Found an issue? Let us know!
- 💡 **Suggest improvements** - Have ideas for better features?
- 🔧 **Submit pull requests** - Share your enhancements and solutions
- 📖 **Improve documentation** - Help make the project clearer

Feel free to open issues or reach out through GitHub for any questions or suggestions.

## 👨‍💻 Author

Created by **[Dawid Olko](https://github.com/dawidolko)** and **Piotr Smoła** - Developed for the Data Warehousing course. Part of the data science and machine learning series.

## ♿ Accessibility

On the project page, an accessibility panel in the corner changes text size, contrast, font and motion, and remembers the choice on the device. It sits on top of the markup and does not replace accessible markup.

## ❤️ Support

Like the project? You can support it with [GitHub Sponsors](https://github.com/sponsors/dawidolko) or [Buy Coffee](https://buycoffee.to/dawidolko).

## 📄 License

This project is open source and available under the [MIT License](LICENSE). Dependencies keep their own licences, listed in [CREDITS.md](CREDITS.md).
