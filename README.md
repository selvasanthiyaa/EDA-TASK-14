EDA Task 14 – Exploratory Data Analysis
Overview
This README documents the uploaded EDA Task 14 notebook. It includes the notebook's code cells and saved outputs, including text, tables, and chart images where available.

Notebook Code and Outputs
The code cells and outputs below are reproduced from the uploaded notebook. Notebook markdown explanations are included in their original order.

Code Cell 1
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
Output: No saved output for this cell.

Code Cell 2
df = pd.read_csv("/content/hotel_bookings.csv")
Output: No saved output for this cell.

Code Cell 3
print(df.head())

print(df.info())

print("Rows and Columns:", df.shape)

print(df.describe())
Output

          hotel  is_canceled  lead_time  arrival_date_year arrival_date_month  \
0  Resort Hotel            0        342               2015               July   
1  Resort Hotel            0        737               2015               July   
2  Resort Hotel            0          7               2015               July   
3  Resort Hotel            0         13               2015               July   
4  Resort Hotel            0         14               2015               July   

   arrival_date_week_number  arrival_date_day_of_month  \
0                        27                          1   
1                        27                          1   
2                        27                          1   
3                        27                          1   
4                        27                          1   

   stays_in_weekend_nights  stays_in_week_nights  adults  ...  deposit_type  \
0                        0                     0       2  ...    No Deposit   
1                        0                     0       2  ...    No Deposit   
2                        0                     1       1  ...    No Deposit   
3                        0                     1       1  ...    No Deposit   
4                        0                     2       2  ...    No Deposit   

   agent company days_in_waiting_list customer_type   adr  \
0    NaN     NaN                    0     Transient   0.0   
1    NaN     NaN                    0     Transient   0.0   
2    NaN     NaN                    0     Transient  75.0   
3  304.0     NaN                    0     Transient  75.0   
4  240.0     NaN                    0     Transient  98.0   

   required_car_parking_spaces  total_of_special_requests  reservation_status  \
0                            0                          0           Check-Out   
1                            0                          0           Check-Out   
2                            0                          0           Check-Out   
3                            0                          0           Check-Out   
4                            0                          1           Check-Out   

  reservation_status_date  
0              2015-07-01  
1              2015-07-01  
2              2015-07-02  
3              2015-07-02  
4              2015-07-03  

[5 rows x 32 columns]
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 119390 entries, 0 to 119389
Data columns (total 32 columns):
 #   Column                          Non-Null Count   Dtype  
---  ------                          --------------   -----  
 0   hotel                           119390 non-null  object 
 1   is_canceled                     119390 non-null  int64  
 2   lead_time                       119390 non-null  int64  
 3   arrival_date_year               119390 non-null  int64  
 4   arrival_date_month              119390 non-null  object 
 5   arrival_date_week_number        119390 non-null  int64  
 6   arrival_date_day_of_month       119390 non-null  int64  
 7   stays_in_weekend_nights         119390 non-null  int64  
 8   stays_in_week_nights            119390 non-null  int64  
 9   adults                          119390 non-null  int64  
 10  children                        119386 non-null  float64
 11  babies                          119390 non-null  int64  
 12  meal                            119390 non-null  object 
 13  country                         118902 non-null  object 
 14  market_segment                  119390 non-null  object 
 15  distribution_channel            119390 non-null  object 
 16  is_repeated_guest               119390 non-null  int64  
 17  previous_cancellations          119390 non-null  int64  
 18  previous_bookings_not_canceled  119390 non-null  int64  
 19  reserved_room_type              119390 non-null  object 
 20  assigned_room_type              119390 non-null  object 
 21  booking_changes                 119390 non-null  int64  
 22  deposit_type                    119390 non-null  object 
 23  agent                           103050 non-null  float64
 24  company                         6797 non-null    float64
 25  days_in_waiting_list            119390 non-null  int64  
 26  customer_type                   119390 non-null  object 
 27  adr                             119390 non-null  float64
 28  required_car_parking_spaces     119390 non-null  int64  
 29  total_of_special_requests       119390 non-null  int64  
 30  reservation_status              119390 non-null  object 
 31  reservation_status_date         119390 non-null  object 
dtypes: float64(4), int64(16), object(12)
memory usage: 29.1+ MB
None
Rows and Columns: (119390, 32)
         is_canceled      lead_time  arrival_date_year  \
count  119390.000000  119390.000000      119390.000000   
mean        0.370416     104.011416        2016.156554   
std         0.482918     106.863097           0.707476   
min         0.000000       0.000000        2015.000000   
25%         0.000000      18.000000        2016.000000   
50%         0.000000      69.000000        2016.000000   
75%         1.000000     160.000000        2017.000000   
max         1.000000     737.000000        2017.000000   

       arrival_date_week_number  arrival_date_day_of_month  \
count             119390.000000              119390.000000   
mean                  27.165173                  15.798241   
std                   13.605138                   8.780829   
min                    1.000000                   1.000000   
25%                   16.000000                   8.000000   
50%                   28.000000                  16.000000   
75%                   38.000000                  23.000000   
max                   53.000000                  31.000000   

       stays_in_weekend_nights  stays_in_week_nights         adults  \
count            119390.000000         119390.000000  119390.000000   
mean                  0.927599              2.500302       1.856403   
std                   0.998613              1.908286       0.579261   
min                   0.000000              0.000000       0.000000   
25%                   0.000000              1.000000       2.000000   
50%                   1.000000              2.000000       2.000000   
75%                   2.000000              3.000000       2.000000   
max                  19.000000             50.000000      55.000000   

            children         babies  is_repeated_guest  \
count  119386.000000  119390.000000      119390.000000   
mean        0.103890       0.007949           0.031912   
std         0.398561       0.097436           0.175767   
min         0.000000       0.000000           0.000000   
25%         0.000000       0.000000           0.000000   
50%         0.000000       0.000000           0.000000   
75%         0.000000       0.000000           0.000000   
max        10.000000      10.000000           1.000000   

       previous_cancellations  previous_bookings_not_canceled  \
count           119390.000000                   119390.000000   
mean                 0.087118                        0.137097   
std                  0.844336                        1.497437   
min                  0.000000                        0.000000   
25%                  0.000000                        0.000000   
50%                  0.000000                        0.000000   
75%                  0.000000                        0.000000   
max                 26.000000                       72.000000   

       booking_changes          agent      company  days_in_waiting_list  \
count    119390.000000  103050.000000  6797.000000         119390.000000   
mean          0.221124      86.693382   189.266735              2.321149   
std           0.652306     110.774548   131.655015             17.594721   
min           0.000000       1.000000     6.000000              0.000000   
25%           0.000000       9.000000    62.000000              0.000000   
50%           0.000000      14.000000   179.000000              0.000000   
75%           0.000000     229.000000   270.000000              0.000000   
max          21.000000     535.000000   543.000000            391.000000   

                 adr  required_car_parking_spaces  total_of_special_requests  
count  119390.000000                119390.000000              119390.000000  
mean      101.831122                     0.062518                   0.571363  
std        50.535790                     0.245291                   0.792798  
min        -6.380000                     0.000000                   0.000000  
25%        69.290000                     0.000000                   0.000000  
50%        94.575000                     0.000000                   0.000000  
75%       126.000000                     0.000000                   1.000000  
max      5400.000000                     8.000000                   5.000000
Code Cell 4
print(df[['country', 'agent', 'company']].isnull().sum())

df['country'] = df['country'].fillna('Unknown')

df['agent'] = df['agent'].fillna('Unknown')

df['company'] = df['company'].fillna('Unknown')

print(df[['country', 'agent', 'company']].isnull().sum())
Output

country       488
agent       16340
company    112593
dtype: int64
country    0
agent      0
company    0
dtype: int64
Code Cell 5
df['total_stay'] = (
    df['stays_in_week_nights'] +
    df['stays_in_weekend_nights']
)

print(df[['stays_in_week_nights',
          'stays_in_weekend_nights',
          'total_stay']].head())
Output

   stays_in_week_nights  stays_in_weekend_nights  total_stay
0                     0                        0           0
1                     0                        0           0
2                     1                        0           1
3                     1                        0           1
4                     2                        0           2
Code Cell 6
df['children'] = df['children'].fillna(0)

df['total_guests'] = (
    df['adults'] +
    df['children'] +
    df['babies']
)

print(df[['adults', 'children',
          'babies', 'total_guests']].head())
Output

   adults  children  babies  total_guests
0       2       0.0       0           2.0
1       2       0.0       0           2.0
2       1       0.0       0           1.0
3       1       0.0       0           1.0
4       2       0.0       0           2.0
Code Cell 7
cancellation = df.groupby('hotel')['is_canceled'].mean() * 100

print("Cancellation Percentage:")
print(cancellation)

cancellation_df = cancellation.reset_index()

cancellation_df.columns = [
    'Hotel Type',
    'Cancellation Percentage'
]

print(cancellation_df)
Output

Cancellation Percentage:
hotel
City Hotel      41.726963
Resort Hotel    27.763355
Name: is_canceled, dtype: float64
     Hotel Type  Cancellation Percentage
0    City Hotel                41.726963
1  Resort Hotel                27.763355
Code Cell 8
def detect_outliers(data, column):

    Q1 = data[column].quantile(0.25)
    Q3 = data[column].quantile(0.75)

    IQR = Q3 - Q1

    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR

    outliers = data[
        (data[column] < lower_bound) |
        (data[column] > upper_bound)
    ]

    print("\nColumn:", column)
    print("Q1:", Q1)
    print("Q3:", Q3)
    print("IQR:", IQR)
    print("Lower Bound:", lower_bound)
    print("Upper Bound:", upper_bound)
    print("Number of Outliers:", len(outliers))

    return outliers


lead_time_outliers = detect_outliers(df, 'lead_time')

adr_outliers = detect_outliers(df, 'adr')
Output


Column: lead_time
Q1: 18.0
Q3: 160.0
IQR: 142.0
Lower Bound: -195.0
Upper Bound: 373.0
Number of Outliers: 3005

Column: adr
Q1: 69.29
Q3: 126.0
IQR: 56.709999999999994
Lower Bound: -15.774999999999991
Upper Bound: 211.065
Number of Outliers: 3793
Code Cell 9
segment_cancel = (
    df.groupby(['market_segment', 'hotel'])['is_canceled']
    .mean()
    .reset_index()
)

segment_cancel['cancellation_rate'] = (
    segment_cancel['is_canceled'] * 100
)

print(segment_cancel)

plt.figure(figsize=(12, 6))

sns.barplot(
    data=segment_cancel,
    x='market_segment',
    y='cancellation_rate',
    hue='hotel'
)

plt.title('Cancellation Rates Across Market Segments and Hotel Types')
plt.xlabel('Market Segment')
plt.ylabel('Cancellation Rate (%)')
plt.xticks(rotation=45)
plt.legend(title='Hotel Type')

plt.tight_layout()
plt.show()
Output

   market_segment         hotel  is_canceled  cancellation_rate
0        Aviation    City Hotel     0.219409          21.940928
1   Complementary    City Hotel     0.118081          11.808118
2   Complementary  Resort Hotel     0.164179          16.417910
3       Corporate    City Hotel     0.214668          21.466845
4       Corporate  Resort Hotel     0.152014          15.201386
5          Direct    City Hotel     0.173314          17.331364
6          Direct  Resort Hotel     0.134807          13.480731
7          Groups    City Hotel     0.688587          68.858676
8          Groups  Resort Hotel     0.423920          42.392049
9   Offline TA/TO    City Hotel     0.428316          42.831552
10  Offline TA/TO  Resort Hotel     0.152302          15.230193
11      Online TA    City Hotel     0.373981          37.398059
12      Online TA  Resort Hotel     0.352417          35.241694
13      Undefined    City Hotel     1.000000         100.000000

<Figure size 1200x600 with 1 Axes>
image
Code Cell 10
df['arrival_date'] = pd.to_datetime(
    df['arrival_date_year'].astype(str) + '-' +
    df['arrival_date_month'] + '-' +
    df['arrival_date_day_of_month'].astype(str),
    format='%Y-%B-%d',
    errors='coerce'
)

df['arrival_year'] = df['arrival_date'].dt.year

df['arrival_month'] = df['arrival_date'].dt.month

monthly_arrivals = (
    df.groupby(['arrival_year', 'arrival_month'])
    .size()
    .reset_index(name='total_bookings')
)

monthly_arrivals['month_date'] = pd.to_datetime(
    monthly_arrivals['arrival_year'].astype(str) + '-' +
    monthly_arrivals['arrival_month'].astype(str) + '-01'
)

monthly_arrivals = monthly_arrivals.sort_values('month_date')

print(monthly_arrivals.head())
Output

   arrival_year  arrival_month  total_bookings month_date
0          2015              7            2776 2015-07-01
1          2015              8            3889 2015-08-01
2          2015              9            5114 2015-09-01
3          2015             10            4957 2015-10-01
4          2015             11            2340 2015-11-01
Code Cell 11
plt.figure(figsize=(14, 6))

sns.lineplot(
    data=monthly_arrivals,
    x='month_date',
    y='total_bookings',
    marker='o'
)

plt.title('Monthly Hotel Arrival Trends')
plt.xlabel('Month and Year')
plt.ylabel('Number of Bookings')
plt.xticks(rotation=45)

plt.grid(True)
plt.tight_layout()
plt.show()
Output

<Figure size 1400x600 with 1 Axes>
image
Code Cell 12
valid_adr = df[
    (df['is_canceled'] == 0) &
    (df['adr'] >= 0)
].copy()

monthly_adr = (
    valid_adr.groupby(['arrival_year', 'arrival_month'])['adr']
    .mean()
    .reset_index()
)

monthly_adr['month_date'] = pd.to_datetime(
    monthly_adr['arrival_year'].astype(str) + '-' +
    monthly_adr['arrival_month'].astype(str) + '-01'
)

monthly_adr = monthly_adr.sort_values('month_date')

print(monthly_adr.head())
Output

   arrival_year  arrival_month         adr month_date
0          2015              7  109.599314 2015-07-01
1          2015              8  114.290258 2015-08-01
2          2015              9   98.327675 2015-09-01
3          2015             10   79.486047 2015-10-01
4          2015             11   58.749849 2015-11-01
Code Cell 13
plt.figure(figsize=(14, 6))

sns.lineplot(
    data=monthly_adr,
    x='month_date',
    y='adr',
    marker='o'
)

plt.title('Monthly Average Daily Rate (ADR) Fluctuations')
plt.xlabel('Month and Year')
plt.ylabel('Average Daily Rate')

plt.xticks(rotation=45)
plt.grid(True)
plt.tight_layout()
plt.show()
Output

<Figure size 1400x600 with 1 Axes>
image
Code Cell 14
hotel_arrivals = (
    df[df['is_canceled'] == 0]
    .groupby([
        'arrival_year',
        'arrival_month',
        'hotel'
    ])
    .size()
    .reset_index(name='arrivals')
)

hotel_arrivals['month_date'] = pd.to_datetime(
    hotel_arrivals['arrival_year'].astype(str) + '-' +
    hotel_arrivals['arrival_month'].astype(str) + '-01'
)

plt.figure(figsize=(14, 6))

sns.lineplot(
    data=hotel_arrivals,
    x='month_date',
    y='arrivals',
    hue='hotel',
    marker='o'
)

plt.title('Monthly Arrivals by Hotel Type')
plt.xlabel('Month')
plt.ylabel('Number of Actual Arrivals')
plt.xticks(rotation=45)
plt.legend(title='Hotel Type')
plt.grid(True)
plt.tight_layout()
plt.show()
Output

<Figure size 1400x600 with 1 Axes>
image
Code Cell 15
df['booking_status'] = df['is_canceled'].map({
    0: 'Not Cancelled',
    1: 'Cancelled'
})

plt.figure(figsize=(10, 6))

sns.boxplot(
    data=df,
    x='booking_status',
    y='lead_time'
)

plt.title('Lead Time Distribution: Cancelled vs Non-Cancelled')
plt.xlabel('Booking Status')
plt.ylabel('Lead Time (Days)')

plt.tight_layout()
plt.show()
Output

<Figure size 1000x600 with 1 Axes>
image
Code Cell 16
lead_time_summary = (
    df.groupby('booking_status')['lead_time']
    .agg(['count', 'mean', 'median', 'min', 'max'])
)

print(lead_time_summary)
Output

                count        mean  median  min  max
booking_status                                     
Cancelled       44224  144.848815   113.0    0  629
Not Cancelled   75166   79.984687    45.0    0  737
Code Cell 17
df['lead_time_category'] = pd.cut(
    df['lead_time'],
    bins=[-1, 7, 30, 90, 180, 365, float('inf')],
    labels=[
        '0-7 Days',
        '8-30 Days',
        '31-90 Days',
        '91-180 Days',
        '181-365 Days',
        'Above 365 Days'
    ]
)

lead_cancel = (
    df.groupby('lead_time_category', observed=False)['is_canceled']
    .mean() * 100
)

print("Cancellation Rate by Lead Time:")
print(lead_cancel)

plt.figure(figsize=(11, 5))

sns.barplot(
    x=lead_cancel.index,
    y=lead_cancel.values
)

plt.title('Cancellation Rate by Booking Lead Time')
plt.xlabel('Lead Time Category')
plt.ylabel('Cancellation Rate (%)')
plt.xticks(rotation=30)

plt.tight_layout()
plt.show()
Output

Cancellation Rate by Lead Time:
lead_time_category
0-7 Days           9.632331
8-30 Days         27.863924
31-90 Days        37.698372
91-180 Days       44.710466
181-365 Days      55.453955
Above 365 Days    67.662008
Name: is_canceled, dtype: float64

<Figure size 1100x500 with 1 Axes>
image
Notes
Outputs are copied from the saved execution results in the notebook.
Cells without saved outputs are marked accordingly.
Run the notebook in Jupyter Notebook or Google Colab to regenerate outputs.
