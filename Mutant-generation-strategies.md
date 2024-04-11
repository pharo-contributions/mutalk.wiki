Mutant generation strategies are objects that describe a way to generate mutants for the analysis. They also rely on a mutant selection strategy to shuffle the mutant collection before returning it.  
There are 4 types of strategies:
* [MTAllMutantGenerationStrategy](#mtallmutantgenerationstrategy)
* [MTSelectingFromCoverageMutantGenerationStrategy](#mtselectingfromcoveragemutantgenerationstrategy)
* [MTManualMutatedMethodMutantGenerationStrategy](#mtmanualmutatedmethodgenerationstrategy)
* [MTManualMutantGenerationStrategy](#mtmanualmutantgenerationstrategy)

## MTAllMutantGenerationStrategy

_This is the default mutant generation strategy used by the analysis._  
This strategy generates mutant from all methods of all the classes of the analysis.  
To use this strategy:
```smalltalk
analysis mutantGenerationStrategy: MTAllMutantGenerationStrategy new
```

## MTSelectingFromCoverageMutantGenerationStrategy

This strategy uses only the methods covered by tests to generate mutants. It can make the analysis faster, as there will be less mutants to evaluate.  
To use this strategy:
```smalltalk
analysis mutantGenerationStrategy: MTSelectingFromCoverageMutantGenerationStrategy new
```

## MTManualMutatedMethodMutantGenerationStrategy

This strategy uses a specific method collection given at instance creation to generate mutants.  
To use this strategy and give it a method collection named "methodCollection":
```smalltalk
analysis mutantGenerationStrategy: MTManualMutatedMethodMutantGenerationStrategy new targetMethods: methodCollection
```

## MTManualMutantGenerationStrategy

This strategy doesn't really generate mutants by itself, it simply returns the mutant collection it was given at instance creation. It is designed to be used in some specific tests, but it can absolutely be used in regular analysis as well.  
To use it with a mutant collection called "mutantCollection": 
```smalltalk
analysis mutantGenerationStrategy: MTManualMutantGenerationStrategy new mutations: mutantCollection
```

Check [this page](https://github.com/pharo-contributions/mutalk/wiki/Mutant-selection-strategies) to know more about the mutant selection strategies.