# Documentation


## APIFlowContext

APIFlowContext is the starting point of forward-feeding logic.


### Public Properties

`public IReadOnlyList<ApiContext>? Response { get; private set; }`

Most recent API execution response context(s).

---

`public IReadOnlyList<ApiContext> Chain { get; private set; }`

List of all API execution response contexts.

---

`public EndpointInputModel Inputs { get; private set; }`

Inputs acquired from the outputs of previous endpoint executions.


### Public Methods


`public TModel GetValue<T, TModel>(IReadOnlyList<ApiContext> ctx)`

Get value of an API execution using APIFlow.

---

`public APIFlowContext Walk<T>(Action<T, EndpointInputModel>? overrideContext = null, bool aggregateContext = false)`

Walk the chain of API executions. (Execute APIContext(s)).


---

# Example

```

var apiContext = new APIFlowContext();

apiContext.Walk<UserContext(); // Execute UserContext
apiContext.Walk<UserInformationContext>(); // Execute UserInformationContext

```