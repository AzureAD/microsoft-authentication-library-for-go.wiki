## Using Custom HTTP Client

MSAL Go uses interfaces called `HTTPManager` and `HTTPManagerResponse` to handle its HTTP operations. A default implementation of this interface is provided and is automatically used; however, if you want to use a custom HTTP client, all you need to do is provide implementations of these interfaces.

```go
type HTTPManager interface {
	Get(url string, requestHeaders map[string]string) (HTTPManagerResponse, error)
	Post(url string, body string, requestHeaders map[string]string) (HTTPManagerResponse, error)
}
```

```go
type HTTPManagerResponse interface {
	GetResponseCode() int
	GetResponseData() string
	GetHeaders() map[string]string
}
```

After creating implentations of these interfaces, you can just set the `HTTPManager` of the public/confidential client app instance.
```go
clientApp.SetHTTPManager(customHTTPManager)
```