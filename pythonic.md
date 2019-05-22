```
>>> temp_dict = {"a":{"num":5},"b":{"num":6},"c":{"num":5}}
>>> num_list = [temp_dict[item]["num"] for item in temp_dict]
>>> num_list
[5, 5, 6]
>>> from collections import Counter
>>> Counter(num_list)
Counter({5: 2, 6: 1})
>>> print Counter(num_list)
Counter({5: 2, 6: 1})
>>> dict(Counter(num_list))
{5: 2, 6: 1}
```