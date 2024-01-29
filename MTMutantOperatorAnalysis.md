# MTMutantOperatorAnalysis

The _**MTMutantOperatorAnalysis**_ is meant to give information about the number of mutants that the MuTalk's set of mutant operators generates on given classes/packages.

## How to use

The MTMutantOperatorAnalysis can be used in two ways:
* on classes:
  * ```smalltalk
    analysis := MTMutantOperatorAnalysis forClasses: { UUID }
    ```
* or on packages:
  * ```smalltalk
    analysis := MTMutantOperatorAnalysis forPackages: { 'Network-UUID' }
    ```

Then you can ask for the collection of operators that produce more than a number of mutants:
* ```smalltalk
  analysis operatorsProducingOverXMutants: 5
  ```
or less:
* ```smalltalk
  analysis operatorsProducingUnderXMutants: 5
  ```