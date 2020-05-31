1. Prep the data
```python
import pandas as pd
import numpy as np

import seaborn as sns

df = pd.read_csv('../DATA/fake_reg.csv')

df.head()

sns.pairplot(df)

from sklearn.model_selection import train_test_split

X = df[['feature1','feature2']].values

y = df['price'].values

X

train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

X_train.shape

X_test.shape

from sklearn.preprocessing import MinMaxScaler

help(MinMaxScaler)

scaler = MinMaxScaler()

scaler.fit(X_train)

X_train = scaler.transform(X_train)

X_test = scaler.transform(X_test)

X_train.max()
```

2. Train it
```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense

model = Sequential()

model.add(Dense(4,activation='relu'))
model.add(Dense(4,activation='relu'))
model.add(Dense(4,activation='relu'))

model.add(Dense(1))

model.compile(optimizer='rmsprop',loss='mse')

model.fit(x=X_train,y=y_train,epochs=250,verbose=1)

loss_df=pd.DataFrame(model.history.history)
loss_df.plot()


```

3. Measure the perf errors
```python
model.evaluate(X_test,y_test,verbose=0)

model.evaluate(X_train,y_train,verbose=0)

test_predictions = model.predict(X_test)

test_predictions = pd.Series(test_predictions.reshape(300,))

pred_df = pd.DataFrame(y_test, columns=['Test True Y'])

pred_df = pd.concat([pred_df, test_predictions], axis=1)

pred_df

pred_df.columns=['Test True Y', 'Model Predictions']

sns.scatterplot(x='Test True Y', y='Model Predictions', data=pred_df)

from sklearn.metrics import mean_absolute_error, mean_squared_error

mean_absolute_error(pred_df['Test True Y'], pred_df['Model Predictions'])

df.describe()

mean_squared_error(pred_df['Test True Y'], pred_df['Model Predictions'])**0.5
````

4. Predict
```python
new_gem=[[998,1000]]

new_gem = scaler.transform(new_gem)

model.predict(new_gem)

```
```python
from tensorflow.keras.models import load_model

model.save('my_gem_model.h5')

later_model = load_model('my_gem_model.h5')

later_model.predict(new_gem)
```

***

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv('../DATA/kc_house_data.csv')

df.isnull().sum()

df.describe()

df.describe().transpose()

plt.figure(figsize=(10,6))
sns.distplot(df['price'])

sns.countplot(df['bedrooms'])

df.corr()['price'].sort_values()

plt.figure(figsize=(10,5))
sns.scatterplot(x='price',y='sqft_living',data=df)

plt.figure(figsize=(10,5))
sns.boxplot(x='bedrooms',y='price',data=df)

df.columns

plt.figure(figsize=(12,8))
sns.scatterplot(x='price',y='long',data=df)

plt.figure(figsize=(12,8))
sns.scatterplot(x='price',y='lat',data=df)

plt.figure(figsize=(12,8))
sns.scatterplot(x='long',y='lat',data=df)

plt.figure(figsize=(12,8))
sns.scatterplot(x='long',y='lat',data=df,hue='price')

df.sort_values('price',ascending=False).head(20)

len(df)*0.01

non_top_1_perc = df.sort_values('price',ascending=False).iloc[216:]

plt.figure(figsize=(12,8))
sns.scatterplot(x='long',y='lat',data=non_top_1_perc,hue='price',edgecolor=None,alpha=0.2,palette='RdYlGn')

sns.boxplot(x='waterfront',y='price',data=df)

df = df.drop('id',axis=1)

df['date'] = pd.to_datetime(df['date'])

df['date']

df['year'] = df['date'].apply(lambda date: date.month)

def year_extraction(date):
    return date.year

df['year'] = df['date'].apply(lambda date: date.year)

df['year'] = df['date'].apply(lambda date: date.year)
df['month'] = df['date'].apply(lambda date: date.month)

df.head()

plt.figure(figsize=(10,6))
sns.boxplot(x='month',y='price',data=df)

df.groupby('year').mean()['price'].plot()

df = df.drop('date',axis=1)

df.head()

df['zipcode'].value_counts()

df = df.drop('zipcode',axis=1)

df['yr_renovated'].value_counts()

df['sqft_basement'].value_counts()

X = df.drop('price',axis=1).values
y = df['price'].values

from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=101)

from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()

X_train = scaler.fit_transform(X_train)

X_test = scaler.transform(X_test)

from tensorflow.keras.models import Sequential

from tensorflow.keras.layers import Dense

X_train.shape

model = Sequential()

model.add(Dense(19,activation='relu'))
model.add(Dense(19,activation='relu'))
model.add(Dense(19,activation='relu'))
model.add(Dense(19,activation='relu'))

model.add(Dense(1))

model.compile(optimizer='adam',loss='mse')

model.fit(x=X_train,y=y_train,validation_data=(X_test,y_test),batch_size=128,epochs=400)

losses = pd.DataFarme(model.history.history)

losses.plot()

from sklearn.metrics import mean_squared_error,mean_absolute_error,explained_variance_score

predictions = model.predict(X_test)

np.sqrt(mean_squared_error(y_test, predictions))

mean_absolute_error(y_test,predictions)

df['price'].describe()

5.402966e+05

explained_variance_score(y_test,predictions)

plt.figure(figsize=(12,6))
plt.scatter(y_test,predictions)
plt.plot(y_test,y_test,'r')

single_house = df.drop('price',axis=1).iloc[0]

single_house = scaler.transform(single_house.values.reshape(-1,19))

model.predict(single_house)

df.head(1)

```