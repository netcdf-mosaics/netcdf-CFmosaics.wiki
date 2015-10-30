# Possible APIs by example

```python
rg = netCDF4.Dataset('data.nc')

# Normally
foo = rg.variables('foo')[23:56,:,:]

# Returns numpy array
foo = rg.variables('foo').region() # Global
foo = rg.variables('foo').region('y=-32.1:45.3','x=2.0:14.3','t=128 days')
foo = rg.variables('foo').region('-32.1:45.3','2.0:14.3','2013-08-13 12:32')
foo = rg.variables('foo').region((-32.1,45.3),(2.0,14.3),(32532.,32570.))
foo = rg.variables('foo').region('y=-32.1:','x=:14.3') # y>=-32.1 and x<=14.3
foo = rg.variables('foo').region((-32.1:,None),(None,:14.3)) # y>=-32.1 and x<=14.3
foo = rg.variables('foo').region('-32.1:45.3','2.0:14.3','2013-08-13 12:32')

# Return tuple (x,y,z,t,data,meta?)
foo_tup = rg.variables('foo').tregion('y=-32.1:45.3','x=2.0:14.3','t=128 days')
# Return x,y,z,t,data?
x,y,z,t,foo = rg.variables('foo').tregion('y=-32.1:45.3','x=2.0:14.3','t=128 days')

# Return class ? No longer a thin layer 
foo = rg.variables('foo').MRegion('y=-32.1:45.3','x=2.0:14.3','t=128 days')

# Spatial operations such as averaging should be at a higher level 
# We can however provide all of the necessary grid information 

fooType= rg.variables('foo').regionType('-32.1:45.3','2.0:14.3','2013-08-13 12:32') #?

# Interpretting meta-data
foo = rg.variables('foo').regioninfo() # Summarize everything you need to know about the coordinate systems
```