# covid-data-analysis
Basic data analysis of COVID dataset using pandas and NumPy
# 🦠 COVID Data Analysis / Анализ данных COVID

This project is a basic example of working with a COVID-19 dataset using Python libraries such as NumPy and pandas. It demonstrates data loading, filtering, aggregation, and feature engineering.

Этот проект представляет собой простой пример работы с набором данных о COVID-19 с использованием библиотек Python — NumPy и pandas. В нём выполняется загрузка данных, фильтрация, группировка и создание новых признаков.

---

## 📦 Libraries Used / Используемые библиотеки

- [NumPy](https://numpy.org/)
- [pandas](https://pandas.pydata.org/)

To install required libraries / Для установки библиотек:

```bash
pip install numpy pandas

📁 Dataset / Набор данных
Used dataset:
Subset of COVID-19 data (CSV) https://raw.githubusercontent.com/DataRepo2019/Data-files/master/subset-covid-data.csv
Используемый набор данных:
Файл CSV с подмножеством данных по COVID-19 https://raw.githubusercontent.com/DataRepo2019/Data-files/master/subset-covid-data.csv

1. Display first 10 rows
Вывод первых 10 строк
dataframe1.head(10)

2. Filter rows where number of cases > 50
Отфильтровать строки, где количество случаев > 50
filtered_dataframe = dataframe1[dataframe1['cases'] > 50]

3. Average number of cases and deaths per continent
Среднее количество случаев и смертей по континентам:
mean_cases_deaths_by_continent = dataframe1.groupby('continent')[['cases', 'deaths']].mean()

4. Add new column — cases per million
Добавить новый столбец — случаев на миллион человек
dataframe1['cases_per_million'] = (dataframe1['cases'] / dataframe1['population']) * 1_000_000

5. Replace missing values in cases with 0
 Заменить пропущенные значения в cases на 0
dataframe1['cases'] = dataframe1['cases'].fillna(0)

6. Sort data by number of cases (descending)
 Отсортировать по убыванию количества случаев
sorted_dataframe1 = dataframe1.sort_values(by='cases', ascending=False)

7. Select only columns: country, cases, deaths
Оставить только столбцы — страна, случаи, смерти
stol = dataframe1[['country', 'cases', 'deaths']]

8. Set country_code as index
Установить country_code как индекс
dataframe1.set_index('country_code', inplace=True)


