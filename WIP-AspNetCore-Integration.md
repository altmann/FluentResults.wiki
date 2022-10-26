# Returning Result Objects from ASP.NET Core Controller

It is one of the most common usecases to use an ASP.NET Core API controller to provide functionality to the external world (other systems, frontend, etc). A controller action is executed and return a response. If the controller action is executed successfully then a success response (Http status code 200) with a value is returned. If the controller action is not executed successfully then a failure response is returned. The reason of a failure response can be very different 
| Failure type                     | Returning Http status code |
| -------------------------------- | -------------------------- |
| failed business validation/rules | 400 - Bad Request          |
| no entity found                  | 404 - Not Found            |
| User is not authorized           | 401 - Unauthorized         |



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


