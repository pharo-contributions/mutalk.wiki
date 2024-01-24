# MTMatrix

A _**MTMatrix**_ represents the results of some mutations against some tests. A blue box means the test fails for the mutation.  
![image](https://github.com/pharo-contributions/mutalk/assets/124769707/f23e650a-1abe-4b06-9604-41e5bc5e7b2f)


## How to use

There are 4 ways to create a _**MTMatrix**_ depending on the situation:
* using a class:
    * ```smalltalk
      matrix := MTMatrix forAClass: MTAuxiliarClassForMatrix
      ```
* using collections of classes and tests:
    * ```smalltalk
      matrix := MTMatrix forClasses: { UUID } andTests: { UUIDTest. UUIDPrimitivesTest }
      ```
* using a package (when the test package simply has the suffixe "-Tests":
    * ```smalltalk
      matrix := MTMatrix forAPackage: 'Athens-Core'
      ```
* using a package and a test package:
    * ```smalltalk
      matrix := MTMatrix forAPackage: 'Network-UUID' andTestPackage: 'Network-Tests'
      ```

## Features

Now that you have your matrix, you can get several information about the mutations of your subject with it.  
But before that you need to build it with:
* ```smalltalk
  matrix build
  ```

These are the information you can get:

### Trivial mutants
Mutants killed by every tests:
* ```smalltalk
  matrix trivialMutants inspect
  ```
### Equivalent mutants
Mutants that are killed by the exact same tests.  
`equivalentMutants` returns all sets of mutants mutually equivalent:
* ```smalltalk
  matrix equivalentMutants inspect
  ```
### Included mutants
For a given mutant, all mutants that are killed by the same tests as the given mutant or part of those tests, and no others.  
`includedMutants` returns a dictionary of all mutants and their included mutants:
* ```smalltalk
  matrix includedMutants inspect
  ```
### Visualisation 
A matrix of mutants and tests like the one above:
* ```smalltalk
  matrix generateMatrix
  ```
