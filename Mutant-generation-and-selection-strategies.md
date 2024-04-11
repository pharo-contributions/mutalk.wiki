# Mutant generation strategies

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


# Mutant selection strategies

Mutant selection strategies, as mentionned above, are used to shuffle the mutant collection from the generation strategy before returning it to the analysis.  
There are 5 mutant selection strategies:
* [MTMutantSelectionStrategy](#mtmutantselectionstrategy)
* [MTRandomMutantSelectionStrategy](#mtrandommutantselectionstrategy)
* [MTRandomOperatorMutantSelectionStrategy](#mtrandomoperatormutantselectionstrategy)
* [MTRandomClassMutantSelectionStrategy](#mtrandomclassmutantselectionstrategy)
* [MTRandomMethodMutantSelectionStrategy](#mtrandommethodmutantselectionstrategy)

## MTMutantSelectionStrategy

_This is the default mutant selection strategy used by ***mutant generation strategies*** when created, but not the default one used by the analysis_  
This is the basic selection strategy. It doesn't shuffle the mutant collection, just returns it as it is.  
To use it for your generation strategy:
```smalltalk
analysis mutantGenerationStrategy mutantSelectionStrategy: MTMutantSelectionStrategy new
```

## MTRandomMutantSelectionStrategy

This strategy shuffles completely randomly the mutant collection. This strategy, as well as the others random mutant selection strategies, are especially relevant to use when paired with budgets, because all mutants won't probably be evaluated. So when running the analysis multiple times, the evaluated mutants won't always be the same.  
To use this selection strategy:
```smalltalk
analysis mutantGenerationStrategy mutantSelectionStrategy: MTRandomMutantSelectionStrategy new
```
or directly when creating the generation strategy:
```smalltalk
analysis mutantGenerationStrategy: MTAllMutantGenerationStrategy withRandomMutantSelection
```

## MTRandomOperatorMutantSelectionStrategy

This strategy shuffles the mutant selection in two steps:
- it first randomly selects a mutation operator among the operators of the mutants (it means that if no mutant of the collection comes from the operator "OperatorA", this operator can't be selected)
- then it selects randomly a mutant among the mutants from this operator  
To use this selection strategy:
```smalltalk
analysis mutantGenerationStrategy mutantSelectionStrategy: MTRandomOperatorMutantSelectionStrategy new
```
or directly when creating the generation strategy:
```smalltalk
analysis mutantGenerationStrategy: MTAllMutantGenerationStrategy withRandomOperatorMutantSelection
```