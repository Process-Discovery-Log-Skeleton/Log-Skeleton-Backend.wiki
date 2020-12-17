<h2 align="center">API</h2>

### General
The HTTP-endpoint provided in this project is a service that will accept `HTTP POST`requests with an [XES-Event-log](http://www.xes-standard.org/_media/xes/xesstandarddefinition-2.0.pdf) attached in the body of the request.

#### Starting the API server

🚀 To start the application run:

  ```python -m src.api.server```

This command will start a HTTP server for the API.


#### Using the API

###### Endpoints:

```/event-log```
This HTTP endpoint will accept `POST` requests that contain an `XES` and `CSV` file attached to the request.
The server will store the event log locally in order to reduce communication overhead. In return the server will return a JSON object containing an ID to access the registered event log. Further the endpoint will return the activities occurring in the event log.


```/log-skeleton/<id>```

This HTTP endpoint will return a log-skeleton model based on the event log that is attached in the `<id>`.
Replace the `<id>` parameter with the ID returned from the `/event-log` endpoint.

###### Parameters

- `noise-threshold`: Number between 0 and 1 to specitfy a _noise_threshold_ for the algorithm.
- `extended-trace`: Boolean value indicating whether the trace extension will be included or not.

###### The API-Response

In case the API gets used as it is inteded to be, it will return a JSON object containing the following items:

- `always-after`: Contains a list of tuples representing the _always-after_ relationship.
- `always-before`: Contains a list of tuples representing the _always-before_ relationship.
- `equivalence`: Contains a list of tuples representing the _equivalence_ relationship.
- `never_together`: Contains a list of tuples representing the _never_together_ relationship.
- `next_one_way`: Contains a list of tuples representing the _next_one_way_ relationship.
- `next_both_ways`: Contains a list of tuples representing the _next_both_ways_ relationship.
- `counter`: Contains a JSON object representing the _counter_ relationships.
- `parameters`: Contains a JSON object indicating the parameters applied and further information like IDs of the _trace start_ and _trace end_.

###### Error codes

In case of an error the API will respond with the appropriate HTTP error code. Further an error description will be provided in the response in the `error_msg` field.

#### Examples

The following example will return a log skeleton model for the given log in the body with a noise threshold of _3%_.
`https://<domain>/log-skeleton?noise-threshold=0.03`

The following example will return a log skeleton model for the given log in the body with a noise threshold of _10%_ and it will include the extended traces.
`https://<domain>/log-skeleton?noise-threshold=0.1&extended-trace=true`

The following example will return a _404_ error since there is no route called `/log-skleeton`.
`https://<domain>/log-skleeton?noise-threshold=0.1`


### How it works

##### API request flow

The HTTP server listens for requests. As soon as a request comes in the server will import the event-log from the request using the 
[XES_Importer](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Backend/wiki/XES-Importer). Further the server will extract 
[possible parameters](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Backend/wiki/API#Parameters) from the request.
In case of any bad input the server will send back an error (for more info click [here](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Backend/wiki/API#error-codes)). Otherwise the server will apply the [Log-Skeleton algorithm](https://github.com/Process-Discovery-Log-Skeleton/Log-Skeleton-Backend/wiki/Log-Skeleton) to the event-log. After that the result of the algorithm is returned to the client.
