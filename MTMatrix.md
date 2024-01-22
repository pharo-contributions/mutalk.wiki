# MTMatrix

A _**MTMatrix**_ represents the results of some mutations against some tests. A blue box means the test fails for the mutation.  
![image](https://github.com/pharo-contributions/mutalk/assets/124769707/f23e650a-1abe-4b06-9604-41e5bc5e7b2f)


## How to use

There are 4 ways to create a _**MTMatrix**_ depending on the situation:
* using a class:
```smalltalk
matrix := MTMatrix forAClass: MTAuxiliarClassForMatrix
```
* using collections of classes and tests:
```smalltalk
matrix := MTMatrix forClasses: { UUID } andTests: { UUIDTest. UUIDPrimitivesTest }
```
* using a package (when the test package simply has the suffixe "-Tests":
```smalltalk
matrix := MTMatrix forAPackage: 'Athens-Core'
```
* using a package and a test package:
```smalltalk
matrix := MTMatrix forAPackage: 'Network-UUID' andTestPackage: 'Network-Tests'
```