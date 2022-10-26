

# Usecase - Returning result objects from ASP.NET Core Controller (WORK IN PROGRESS - Preview)

A package to transform FluentResults result objects to http responses using ASP.NET Core. (extensibility)

## Guide to use this package

### Install package

### Define your http responses

In the second step you have to think which information should be returned in which structure from the controller actions. Therefore you have to define your http responses in different cases. 

#### Successfull http response without value (```Result```)

The controller action is executed successfully. 
The default behavior is to return 
```csharp
public class OkResponse
{
    public IEnumerable<ISuccessDto> Successes { get; set; }
}

public interface ISuccessDto
{
    string Message { get; set; }
}
```

- Failed ```Result```


- Successfull ```Result<T>```

- Failed ```Result<T>```


