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
