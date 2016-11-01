Welcome to the `gitrdone4` CS 207 project wiki! The aim is to gather project requirements here and cross them out once we're done with implementing them. Enjoy! :-)

# Project Requirements

## MILESTONE 1

### General stuff
- ~~We should get rid of explicit calls to `super()` in dunder methods~~
- `ArrayTimeSeries` needs refactoring:
- Unify docstrings & enforce PEP 8
- How are we doing on tests?
- Implement repo as a `pyscaffold` package

### Part I
- TimeSeries Class
	- ~~Create folder named `timeseries`~~
	- Implement TimeSeries methods
		- ~~`__init__`~~
		- ~~`__len__`~~
		- ~~`__getitem__`~~
		- ~~`__setitem__`~~
	- ~~abbreviating `__str__` and `__repr__` methods~~
	- docstrings
		- ~~`TimeSeries` class itself~~
		- ~~`__init__`~~
		- ~~`__str__`~~
	- ~~tests~~

### Part II
- iteration methods
	- ~~`__iter__`~~
	- ~~`itertimes`~~
	- ~~`iteritems`~~
- ArrayTimeSeries
	- ~~`__getitem__`~~
	- ~~`__setitem__`~~
	- ~~`__len__`~~

### Part III
- Non-uniform time series
- ArrayTimeSeries
	- ~~storing both values as `np.array`~~
	- ~~checking for same length in `times` and `values`~~
	- ~~`__iter__`~~
	- ~~`itertimes`~~
	- ~~`iteritems`~~
	- ~~`__len__`~~
	- ~~`__getitem__`~~
	- ~~`__setitem__`~~
- ~~`interpolate`~~
- ~~lazy evaluation~~
	- ~~`LazyOperation` class~~
	- ~~`@lazy`~~
	- ~~`lazy_add`~~
	- ~~`lazy_mul`~~
	- ~~`@property TimeSeries.lazy`~~
	- ~~`check_length()` example test~~

### Part IV
- ~~add new methods~~
	- ~~`__contains__`~~
	- ~~`itervalues`~~
	- ~~`times`~~
	- ~~`items`~~
- ~~even more methods~~
	- ~~`__abs__`~~
	- ~~`__bool__`~~
	- ~~`__neg__`~~
	- ~~`__pos__`~~

### Part V
- ~~`TimeSeriesInterface ABC`~~
- ~~`SizedContainerTimeSeriesInterface ABC`~~
- ~~reparent existing classes `TimeSeries`, `ArrayTimeSeries`~~
- ~~create new `StreamTimeSeriesInterface`~~
	- ~~`produce()` that simulates `chunk` values~~
- ~~create `SimulatedTimeSeries` class~~
- ~~mean and std dev~~
	- ~~`mean()` and `std()` at optimal point in hierarchy~~
	- ~~`online_mean()` and `online_std()` for `StreamTimeSeriesInterface`~~