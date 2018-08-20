def my_filter_function(function, iterable):

    iterator = iter(iterable)    
    accumulated_value = next(iterator)
    for x in iterator:
        if (function(x)):
            accumulated_value = x
    return accumulated_value
list =[47,11,42,13]
my_filter_function(lambda x: x%2==0,list)

