## Class name
cls_Better_Access_Open_AI

## Purpose / Description
This class contains methods and properties corresponding to the class "cls_Better_Access_Open_AI".

## Methods
* [CreateCompletion](#CreateCompletion)

## Properties
* [API_Key](#API_Key)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## API_Key

### Description:
With this property you can specify your personal api key.

### Default value:
--

### Sample code:
```vba
myOpenAI.API_Key = "{placeholder for your personal api key}"
```

### Related to:
--

## CreateCompletion

### Description:
Calling this method sends the prompt to the webservice and ask for completion.


### Parameter:
- Success (Out): indicates whether the request was successful
- Completion (Out): Result of the request

### Sample code:
```vba
myOpenAI.CreateCompletion fSuccess, strCompletion
```

### Related to:
-- 