# API Context Configuration Options

An API Context is simply a container for storing previous and future inputs for an API execution.
This context allows you to forward-feed outputs from one API response to the inputs of another endpoint.

## URL Configuration

There may be instances where you will need to pass the ID of an object or table to the query parameter(s) of an endpoint.

For instance, you may pass /Users {User.Id} to /Users?Id={User.Id}. This can be configured as follows:

```

public class UserInformationContext : ApiContext<UserInformation>
{
    public override void ConfigureEndpoint(ref string endpoint, EndpointInputModel inputModel, bool randomizedInput = false)
    {
        base.ConfigureEndpoint(ref endpoint, inputModel, randomizedInput);

        ConfigureEndpoint<UserContext>("Id", (u) => u.Value[0].Id);
    }
}

```

`Apply {User.Id} to {UserInformation.Id} using first object returned from /users endpoints`


## Payload Configuration

Similarly with URL configuration, constructing a payload is straight-forward.

Constructing the payload using the API Context method allows you to automatically generate payloads -- and never have to manually wire up payloads.

For instance, you may want to execute /user/update based on inputs from /users and /users?Id={User.Id} which requires a body payload:

```
{
    "Id": 1,
    "Email": "rand_email_generation@gmail.com"
}
```

You can configure the context like so:

```
[HttpGet()]
[Route("https://aef3c493-6ff3-47a2-be7f-150688405f7e.mock.pstmn.io/UserInformation")]
public override void ApplyContext(EndpointInputModel inputModel)
{
    ConfigureModel<UserContext>((u, o) => o.Id = u.Value?[0].Id ?? 0);
    ConfigureModel<UserContext>((u, o) => o.Email = "rand_email_generation@gmail.com");
}
```

UserID@1 will be update with email address "rand_email_generation@gmail.com".
