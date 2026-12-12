# Predicting Hotel Booking Cancellations Using Classification Models

## Project overview
This project was completed as part of ISE 291: Introduction to Data Science (Term 261). Our team investigated hotel booking cancellations to help hotels improve reservation management, occupancy forecasting, and operational planning. My contribution to the team project was data preparation.

## Objectives
- Explore booking characteristics associated with cancellations.
- Prepare the dataset for supervised binary classification.
- Compare three classification models and identify the best-performing model.

## Dataset
The Hotel Booking Demand dataset contains 119,390 bookings and 32 original variables from two hotels in Portugal between 2015 and 2017. The target variable is `is_canceled` (0 = not canceled, 1 = canceled).

## Methodology
1. Data discovery and quality assessment: examined variable types, missing values, inconsistencies and outliers.
2. Data preparation: handled missing values, removed zero-guest bookings, negative room rates and an extreme average daily rate above 1,000, and engineered five features. The cleaned dataset contains 119,208 records and 37 variables.
3. Exploratory data analysis: investigated cancellation patterns in relation to lead time, deposit type, guest origin and special requests.
4. Model preparation: excluded reservation status and reservation status date to avoid target leakage, encoded categorical features, and used a stratified 80/20 training and testing split.
5. Model building and evaluation: compared Decision Tree, Random Forest and AdaBoost using three-fold stratified cross-validation and test-set performance metrics.

## Results
| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 86.38% | 81.83% | 81.32% | 81.58% | 85.63% |
| Random Forest | 88.97% | 89.40% | 79.71% | 84.28% | 95.77% |
| AdaBoost | 75.03% | 99.45% | 32.84% | 49.37% | 66.37% |

## Key findings
Random Forest achieved the best overall performance, including the highest accuracy, F1-score and ROC-AUC, with a mean cross-validation accuracy of 88.46%. Lead time was its most important feature, followed by non-refundable deposit type, Portuguese guest origin and average daily rate (ADR). Decision Tree achieved slightly higher recall, while AdaBoost achieved high precision but missed many actual cancellations.

## Conclusion
Random Forest can support hotels in identifying high-risk bookings and improving reservation planning. Predictions should support human decisions rather than automatically deny reservations. Since the data covers only two hotels during 2015–2017, further evaluation with newer and more diverse data is recommended.

## Repository files
- `hotel_booking_cancellation.ipynb`: Complete team project, including analysis, code and saved results.
- `hotel_bookings.xls`: Original dataset (CSV-formatted despite the extension, retained to match the notebook).
- `hotel_bookings_cleaned.csv`: Cleaned dataset supplied with the project.
- `requirements.txt`: Python dependencies.

## How to run
Install dependencies with `pip install -r requirements.txt`, open the notebook in Jupyter, and run the cells in order from the repository folder.

## Credits and references
Team project by Alzahraa Alnasser, Aljouri Alshehri and Noor Aljassas. This individual portfolio README focuses on the shared project and my contribution to data preparation.

- [Hotel Booking Demand dataset (Kaggle)](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief*, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126
- [Pandas documentation](https://pandas.pydata.org/docs/)
- [Scikit-learn documentation](https://scikit-learn.org/stable/)

- ## Portfolio Author
Noor Aljassas
s202439340
