

# FluentResults.Extensions.AspNetCore (WORK IN PROGRESS - Preview)

A package to transform FluentResults result objects to http responses using ASP.NET Core. (extensibility)

## Guide to design your http API

### Define your http responses

In the first step you have to think which information should be returned from the controller actions.  define your http responses in various cases. You know that your controller logic return ```Result``` or ```Result<T>``` objects. Depend on the success or failure of the result objects different http response structures makes sense. 

Here is a list of various cases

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


