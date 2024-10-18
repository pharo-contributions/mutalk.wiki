A _**MTMatrix**_ represents the results of some mutations against some tests. A blue box means the test fails for the mutation.  
![image](https://github.com/pharo-contributions/mutalk/assets/124769707/f23e650a-1abe-4b06-9604-41e5bc5e7b2f)


## How to use

There are 4 ways to create a _**MTMatrix**_ depending on the situation:
* using a collection of classes (when the test classes simply have the suffixe "Test"):
    * ```smalltalk
      matrix := MTMatrix forClasses: { UUID. UUIDGenerator }
      ```
* using collections of classes and tests:
    * ```smalltalk
      matrix := MTMatrix forClasses: { UUID. UUIDGenerator } andTests: { UUIDTest. UUIDGeneratorTest }
      ```
* using a collection of packages (when the test packages simply have the suffixe "-Tests"):
    * ```smalltalk
      matrix := MTMatrix forAPackage: { Athens-Core }
      ```
* using collections of packages and test packages:
    * ```smalltalk
      matrix := MTMatrix forAPackage: { Network-UUID } andTestPackage: { Network-Tests }
      ```

## Features

Now that you have your matrix, you can get several information about the mutations of your subject with it.  
But before that you need to build it with:
* ```smalltalk
  matrix build
  ```

### Visualisation of the matrix
* ```smalltalk
  matrix generateMatrix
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