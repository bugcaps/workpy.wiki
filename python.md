.python.py
[source,python]
----
# i just wrote a comment in python
# and maybe one more
----
'''
Created on 2017. 6. 5.

@author: HOME
'''

``def fib(n):``
    ``a,b=0,1``
    ``while b<n:``
        ``print(b,end=' ')``
        ``a,b = b, a+b``
    ``print()``
    
``def fib2(n):``
    ``result=[]``
    ``a,b=0,1``
    ``while b<n:``
        ``result.append(b)``
        ``a,b=b, a+b``
        
    ``return result``

        
    