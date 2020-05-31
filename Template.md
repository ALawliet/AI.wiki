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

```