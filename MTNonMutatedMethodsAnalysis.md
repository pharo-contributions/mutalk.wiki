The _**MTNonMutatedMethodsAnalysis**_ aims to find the methods that MuTalk couldn't mutate. That is to say the methods on which none of the mutant operators could generate a mutation.

## How to use

You can use the MTNonMutatedMethodsAnalysis in two ways:
* on classes:
   * ```smalltalk
     analysis := MTNonMutatedMethodsAnalysis forClasses: { UUID }
     ```
* on packages:
  * ```smalltalk
    analysis := MTNonMutatedMethodsAnalysis forPackages: { 'Network-UUID' }
    ```

Then to get the non mutated methods you simply use:
* ```smalltalk
  analysis findMethodsWithoutMutation inspect
  ```