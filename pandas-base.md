这是一个对pandas简短的介绍，适合新用户。你可以在Cookbook中查看更详细的内容。 
通常，我们要像下面一样导入一些包。

```python
import pandas as pd #导入基本库
import numpy as np
import matplotlib.pyplot as plt
```

# 创建对象

# 用一个包含值的序列创建一个Series，pandas会创建一个默认的整数索引


```python
In [4]: s = pd.Series([1,3,5,np.nan,6,8])
In [5]: s
```




    0    1.0
    1    3.0
    2    5.0
    3    NaN
    4    6.0
    5    8.0
    dtype: float64



## 用numpy数值创建一个带有datetime索引和列标签的数据框


```python
dates = pd.date_range('20130101', periods=6)
dates
```




    DatetimeIndex(['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04',
                   '2013-01-05', '2013-01-06'],
                  dtype='datetime64[ns]', freq='D')




```python
df = pd.DataFrame(np.random.randn(6,4), index=dates, columns=list('ABCD'))
df
```




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>A</th>
      <th>B</th>
      <th>C</th>
      <th>D</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2013-01-01</th>
      <td>0.368035</td>
      <td>2.358217</td>
      <td>1.314372</td>
      <td>-0.632344</td>
    </tr>
    <tr>
      <th>2013-01-02</th>
      <td>1.085417</td>
      <td>0.486940</td>
      <td>-0.963835</td>
      <td>-0.366254</td>
    </tr>
    <tr>
      <th>2013-01-03</th>
      <td>1.961816</td>
      <td>1.189048</td>
      <td>-0.096989</td>
      <td>-1.117396</td>
    </tr>
    <tr>
      <th>2013-01-04</th>
      <td>-0.646948</td>
      <td>-1.969227</td>
      <td>0.710879</td>
      <td>0.281727</td>
    </tr>
    <tr>
      <th>2013-01-05</th>
      <td>-1.793371</td>
      <td>-0.468610</td>
      <td>-1.655321</td>
      <td>1.836502</td>
    </tr>
    <tr>
      <th>2013-01-06</th>
      <td>-0.418370</td>
      <td>0.389660</td>
      <td>0.080241</td>
      <td>1.159148</td>
    </tr>
  </tbody>
</table>
</div>



## 用包含对象的字典创建一个数据框，该方法与创建Series的方法相似。


```python
df2 = pd.DataFrame({ 'A' : 1.,
    ....:                      'B' : pd.Timestamp('20130102'),
    ....:                      'C' : pd.Series(1,index=list(range(4)),dtype='float32'),
    ....:                      'D' : np.array([3] * 4,dtype='int32'),
    ....:                      'E' : pd.Categorical(["test","train","test","train"]),
    ....:                      'F' : 'foo' })
    ....: 
df2
```




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>A</th>
      <th>B</th>
      <th>C</th>
      <th>D</th>
      <th>E</th>
      <th>F</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1.0</td>
      <td>2013-01-02</td>
      <td>1.0</td>
      <td>3</td>
      <td>test</td>
      <td>foo</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1.0</td>
      <td>2013-01-02</td>
      <td>1.0</td>
      <td>3</td>
      <td>train</td>
      <td>foo</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1.0</td>
      <td>2013-01-02</td>
      <td>1.0</td>
      <td>3</td>
      <td>test</td>
      <td>foo</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1.0</td>
      <td>2013-01-02</td>
      <td>1.0</td>
      <td>3</td>
      <td>train</td>
      <td>foo</td>
    </tr>
  </tbody>
</table>
</div>



## 该数据框有特殊的dtypes


```python
df2.dtypes
```




    A           float64
    B    datetime64[ns]
    C           float32
    D             int32
    E          category
    F            object
    dtype: object



 如果你是使用IPython，tab键可以自动激活可选列名（包括其它的属性）。下边就有一个可以被实现的属性的集合。


```python
df2.<TAB>
```


      File "<ipython-input-17-e8d0e54abc86>", line 1
        df2.<TAB>
            ^
    SyntaxError: invalid syntax
    


# 查看数据


```python
查看整个数据的头部或尾部
```


```python
df.head()
```




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>A</th>
      <th>B</th>
      <th>C</th>
      <th>D</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2013-01-01</th>
      <td>0.368035</td>
      <td>2.358217</td>
      <td>1.314372</td>
      <td>-0.632344</td>
    </tr>
    <tr>
      <th>2013-01-02</th>
      <td>1.085417</td>
      <td>0.486940</td>
      <td>-0.963835</td>
      <td>-0.366254</td>
    </tr>
    <tr>
      <th>2013-01-03</th>
      <td>1.961816</td>
      <td>1.189048</td>
      <td>-0.096989</td>
      <td>-1.117396</td>
    </tr>
    <tr>
      <th>2013-01-04</th>
      <td>-0.646948</td>
      <td>-1.969227</td>
      <td>0.710879</td>
      <td>0.281727</td>
    </tr>
    <tr>
      <th>2013-01-05</th>
      <td>-1.793371</td>
      <td>-0.468610</td>
      <td>-1.655321</td>
      <td>1.836502</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.tail(3)
```




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>A</th>
      <th>B</th>
      <th>C</th>
      <th>D</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2013-01-04</th>
      <td>-0.646948</td>
      <td>-1.969227</td>
      <td>0.710879</td>
      <td>0.281727</td>
    </tr>
    <tr>
      <th>2013-01-05</th>
      <td>-1.793371</td>
      <td>-0.468610</td>
      <td>-1.655321</td>
      <td>1.836502</td>
    </tr>
    <tr>
      <th>2013-01-06</th>
      <td>-0.418370</td>
      <td>0.389660</td>
      <td>0.080241</td>
      <td>1.159148</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.index
```




    DatetimeIndex(['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04',
                   '2013-01-05', '2013-01-06'],
                  dtype='datetime64[ns]', freq='D')




```python
df.columns
```




    Index(['A', 'B', 'C', 'D'], dtype='object')




```python
df.values
```




    array([[ 0.36803526,  2.35821739,  1.31437228, -0.63234382],
           [ 1.08541703,  0.48693979, -0.9638353 , -0.36625387],
           [ 1.96181587,  1.18904832, -0.09698905, -1.11739553],
           [-0.6469481 , -1.96922694,  0.71087934,  0.28172666],
           [-1.79337104, -0.46861006, -1.65532142,  1.83650234],
           [-0.41837006,  0.38965977,  0.08024083,  1.1591483 ]])



描述性显示关于数据的简短统计摘要


```python
df.describe()
```




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>A</th>
      <th>B</th>
      <th>C</th>
      <th>D</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>6.000000</td>
      <td>6.000000</td>
      <td>6.000000</td>
      <td>6.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>0.092763</td>
      <td>0.331005</td>
      <td>-0.101776</td>
      <td>0.193564</td>
    </tr>
    <tr>
      <th>std</th>
      <td>1.335697</td>
      <td>1.469968</td>
      <td>1.082191</td>
      <td>1.127254</td>
    </tr>
    <tr>
      <th>min</th>
      <td>-1.793371</td>
      <td>-1.969227</td>
      <td>-1.655321</td>
      <td>-1.117396</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>-0.589804</td>
      <td>-0.254043</td>
      <td>-0.747124</td>
      <td>-0.565821</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>-0.025167</td>
      <td>0.438300</td>
      <td>-0.008374</td>
      <td>-0.042264</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>0.906072</td>
      <td>1.013521</td>
      <td>0.553220</td>
      <td>0.939793</td>
    </tr>
    <tr>
      <th>max</th>
      <td>1.961816</td>
      <td>2.358217</td>
      <td>1.314372</td>
      <td>1.836502</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.T
```




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>2013-01-01 00:00:00</th>
      <th>2013-01-02 00:00:00</th>
      <th>2013-01-03 00:00:00</th>
      <th>2013-01-04 00:00:00</th>
      <th>2013-01-05 00:00:00</th>
      <th>2013-01-06 00:00:00</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>A</th>
      <td>0.368035</td>
      <td>1.085417</td>
      <td>1.961816</td>
      <td>-0.646948</td>
      <td>-1.793371</td>
      <td>-0.418370</td>
    </tr>
    <tr>
      <th>B</th>
      <td>2.358217</td>
      <td>0.486940</td>
      <td>1.189048</td>
      <td>-1.969227</td>
      <td>-0.468610</td>
      <td>0.389660</td>
    </tr>
    <tr>
      <th>C</th>
      <td>1.314372</td>
      <td>-0.963835</td>
      <td>-0.096989</td>
      <td>0.710879</td>
      <td>-1.655321</td>
      <td>0.080241</td>
    </tr>
    <tr>
      <th>D</th>
      <td>-0.632344</td>
      <td>-0.366254</td>
      <td>-1.117396</td>
      <td>0.281727</td>
      <td>1.836502</td>
      <td>1.159148</td>
    </tr>
  </tbody>
</table>
</div>


