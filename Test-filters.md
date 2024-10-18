Test filters are pretty self-explanatory: they filter the tests of the analysis. There are currently 7 types of test filters:

* [MTCompositeTestFilter](#mtcompositetestfilter)
* [MTFreeTestFilter](#mtfreetestfilter)
* [MTBlockTestFilter](#mtblocktestfilter)
* [MTPragmaSelectionTestFilter](#mtpragmaselectiontestfilter)
* [MTPragmaRejectionTestFilter](#mtpragmarejectiontestfilter)
* [MTRedTestFilter](#mtredtestfilter)
* [MTTimeTestFilter](#mttimetestfilter)


## MTCompositeTestFilter

_This is the default test filter used by the analysis, used with a [red test filter](#mtredtestfilter) and a [time test filter](#mttimetestfilter)._  
This test filter works as a combination of multiple test filters. It has a collection of test filters as an attribute, and the test collection passes through each filter. A test is blocked by the composite if any of its filters blocks the test, and it passes through the composite if it passes through all its filters.  
To use the composite with, for example, a red test filter and a 2 seconds time test filter:
```smalltalk
analysis testFilter: (MTCompositeTestFilter for: { MTRedTestFilter . (MTTimeTestFilter for: 2 seconds) })
```

## MTFreeTestFilter

This filter doesn't block anything.
```smalltalk
analysis testFilter: MTFreeTestFilter new.
```

## MTBlockTestFilter

This filter uses a block as its condition. Every test that respects the block condition passes through the filter, and every test that doesn't is blocked by the filter. This is the most generic filter, as you can give it any condition you want.  
For example if you want to use only the tests whose names end with "filter":
```smalltalk
analysis testFilter: (MTBlockTestFilter for: [ :testCase | testCase selector endsWith: 'filter' ]).
```

## MTPragmaSelectionTestFilter

This filter lets pass the tests that contain a given pragma and block all other tests.  
To let the tests with <testPragma> pass:
```smalltalk
analysis testFilter: (MTPragmaSelectionTestFilter for: #testPragma)
```

## MTPragmaRejectionTestFilter

On the contrary this filter lets only the tests that don't contain the given pragma pass, and blocks those with this pragma.  
To block the tests with <testPragma>:
```smalltalk
analysis testFilter: (MTPragmaRejectionTestFilter for: #testPragma)
```

## MTRedTestFilter

This filter rejects the tests that are initially red. That is to say, during the initial test run, if there are tests that fail even without any mutation installed, the filter will remove them.  
To apply this filter:
```smalltalk
analysis testFilter: MTRedTestFilter new
```

## MTTimeTestFilter

This filter selects the tests that take less than the given duration to run. During the initial test run the time taken by each test is saved, so the filter uses those times to select which one it keeps or removes.  
To keep the tests that only take less than 2 seconds to run:
```smalltalk
analysis testFilter: (MTTimeTestFilter for: 2 seconds)
```