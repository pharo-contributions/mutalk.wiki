Test filters are pretty self-explanatory: they filter the tests of the analysis. There are currently 6 types of test filters:

* [MTFreeTestFilter](#mtfreetestfilter)
* [MTBlockTestFilter](#mtblocktestfilter)
* [MTPragmaRejectionTestFilter](#mtpragmarejectiontestfilter)
* [MTPragmaSelectionTestFilter](#mtpragmaselectiontestfilter)
* [MTRedTestFilter](#mtredtestfilter)
* [MTTimeTestFilter](#mttimetestfilter)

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