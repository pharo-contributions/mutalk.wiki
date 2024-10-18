The main entry point for MuTalk is the mutation testing analysis class `MTAnalysis`. This is the object that you will most of the time interact with in order to perform mutation testing on your project.

## The analysis

To apply mutation testing on your code, you first need to configure the analysis.
So let's create it:
```smalltalk
analysis := MTAnalysis new.
```

### What to mutate

Then you need to specify the source code you want to mutate. To do so, you can give the analysis a collection of classes or a collection of packages:
```smalltalk
analysis classesToMutate: { MyClass1 . MyClass2 }.
```
or
```smalltalk
analysis packagesToMutate: { MyPackage1 . MyPackage2 }.
```

### Tests

Finally you should give the analysis the tests that come with the classes you mutate. They should all be green, because if some are already red the analysis won't be able to tell if a mutant is killed or not.
Just like above, you can either give classes or packages:
```smalltalk
analysis testClasses: { MyTestClass1 . MyTestClass2 }.
```
or
```smalltalk
analysis testPackages: { MyTestPackage1 . MyTestPackage2 }.
```

### Default values

You could run the analysis now if you wanted, because all the other parameters are set with default values:
- mutant generation strategy: [MTAllMutantGenerationStrategy](https://github.com/pharo-contributions/mutalk/wiki/Mutant-generation-strategies#mtallmutantgenerationstrategy)
- mutant selection strategy: [MTRandomOperatorMutantSelectionStrategy](https://github.com/pharo-contributions/mutalk/wiki/Mutant-selection-strategies#mtrandomoperatormutantselectionstrategy)
- test selection strategy: [MTSelectingFromCoverageTestSelectionStrategy](https://github.com/pharo-contributions/mutalk/wiki/Test-selection-strategies#mtselectingfromcoveragetestselectionstrategy)
- budget: [MTTimeBudget](https://github.com/pharo-contributions/mutalk/wiki/Budgets#mttimebudget)
- test filter: [MTCompositeTestFilter](https://github.com/pharo-contributions/mutalk/wiki/Test-filters#mtcompositetestfilter) with [MTRedTestFilter
](https://github.com/pharo-contributions/mutalk/wiki/Test-filters#mtredtestfilter) and [MTTimeTestFilter](https://github.com/pharo-contributions/mutalk/wiki/Test-filters#mttimetestfilter) set to not take into account the top 10% most long to run tests
- logger: [MTProgressBarLogger](https://github.com/pharo-contributions/mutalk/wiki/Loggers#mtprogressbarlogger)
- operators: [all](https://github.com/pharo-contributions/mutalk/wiki/Operators) of them

### Run and results

You can now run the analysis and inspect the results:
```smalltalk
analysis run.
analysis generalResult inspect
```
\
To know more on how to configure the analysis, go check the other pages of this [wiki](https://github.com/pharo-contributions/mutalk/wiki).