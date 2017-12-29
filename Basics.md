If you are going to write code in Pyt, you'll need Python 2.7.13, numpy, and scipy.


There are two ways to run code in Pyt.

***

# 1. Inline in another python file  

Start a python file with:

    # -*- coding: utf-8 -*-
    import interpreter2

Then, to run the code, you'll need to do:

    interpreter2.parse(u"<code here>",[])

***

# 2. Run from a file

With Pyt code stored in a file with nothing else in it (doesn't matter the name; the convention is to end it with '.pyt'), run 'pyt.py' as follows:

    python pyt.py -f <filename>