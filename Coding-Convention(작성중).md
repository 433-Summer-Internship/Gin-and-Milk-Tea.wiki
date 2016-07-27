# Coding Convention


## PascalCase
- Namespace
- Type 
- Interface
- Method
- Property
- Event 
- Field
- Enum value 



## camelCase
- Parameter

## Generic Type 
prefix descriptive type parameter names with T
ex) 

    public interface ISessionChannel<TSession> where TSession : ISession{
      TSession Session { get; }    

## Naming of CommonTypes

- Delegate
event에 사용되는 delegate에는 suffix "**EventHandler**"를 붙인다.



## Example
(https://en.wikibooks.org/wiki/C_Sharp_Programming/Naming)
