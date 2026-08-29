# Movie Ratings Analysis Using Python

## Project Overview
This project analyzes a movie dataset using Python data-analysis and visualization libraries. It explores movie ratings, genres, release years, budgets, and revenues to identify patterns and relationships in the data.

## Objectives
- Load and inspect the movie dataset.
- Understand the structure and data types of the dataset.
- Analyze movie ratings by year.
- Study movie revenue and budget.
- Compare movies across genres.
- Examine the relationship between rating and revenue.
- Create visualizations to present the findings clearly.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Dataset
The dataset contains **500 movies** and **7 columns**:

| Column | Description |
|---|---|
| `Title` | Movie title |
| `Genre` | Movie genre |
| `Director` | Movie director |
| `Year` | Release year |
| `Rating` | Movie rating |
| `Budget` | Movie budget |
| `Revenue` | Movie revenue |

## Analysis Performed

### 1. Data Loading and Inspection
The CSV dataset is loaded using Pandas. Basic dataset inspection is performed to understand:
- First few records
- Dataset shape
- Column names
- Data types
- Missing values

### 2. Rating Analysis
Movie ratings are analyzed to understand rating patterns and average ratings across different years.

### 3. Yearly Analysis
Movies are grouped by release year to calculate and compare average ratings over time. The yearly values are sorted before visualization.

### 4. Revenue Analysis
Revenue is analyzed to compare the financial performance of movies. Movies can also be compared based on their revenue values.

### 5. Genre Analysis
Movies are grouped by genre to compare characteristics such as ratings and revenue across different genres.

### 6. Budget and Revenue Relationship
The project examines the relationship between movie budget and revenue using visualizations and analysis.

### 7. Visualizations
The project includes visualizations such as:
- Average rating by year
- Revenue-based comparisons
- Genre comparisons
- Revenue vs. rating
- Other charts used to identify movie-data patterns

## How to Run

1. Install Python.
2. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Place the movie CSV dataset in the same folder as the Python script/notebook.
4. Run the Python script or open the project in Google Colab.

## Expected Output
The project produces tables and charts that help understand:
- Movie rating trends over the years
- Genre-wise movie patterns
- Revenue performance
- Relationships between rating, budget, and revenue

## Conclusion
This project demonstrates how Python can be used for exploratory data analysis of movie data. Pandas is used for data manipulation and grouping, NumPy for numerical analysis, and Matplotlib/Seaborn for visualization.
