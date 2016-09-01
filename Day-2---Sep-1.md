- Started on overview of [Python](https://github.com/rugbyprof/4103-101-IntroOpSys/blob/master/HelperFiles/Python_Intro.md).
- Discussed [mygit](https://github.com/rugbyprof/4103-101-IntroOpSys/blob/master/mygit) python script as an example of what you can do.
- Here is some example code from today:
```python
import random
import pprint

L = [4,5,6,7,3,4,5,6,7,8]
print(L)

L.append(88)

print(L)

L[4] = 33

print(L)

print(len(L))

L.insert(len(L),99)

L.remove(5)

print(L)

LL = ["banana","red",99,'your momma']
print(LL)

L.append(LL)

print(L)

for x in L:
	if type(x) is list:
		for z in x:
			print(z)
	else:
	    print(x)
	    
My2DList = []

for i in range(10):
	My2DList.append([])
	for j in range(10):
		My2DList[i].append(j)
		


pp = pprint.PrettyPrinter(depth=4)

pp.pprint(My2DList)

dict = {}

dict['apples'] = 99
dict['pears'] = 88
dict['porn mags'] = 999
dict['random'] = [2,3,4,5,6]
dict[5] = "hello world"

for x in dict:
    print(x)
# would print all the keys

for x,y in dict.items():
   print(x,y)
# would print the key and the item
```


