# Enabling ESTS Regional support 
## Specify region 

``` go
app, err := confidential.New("your_client_id", credential,
		confidential.WithAuthority("your_authority"),
		confidential.WithAzureRegion("your_region"), // Refer: https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.management.resourcemanager.fluent.core.region?view=azure-dotnet
		confidential.WithX5C())
if err != nil {
	log.Fatal(err)
}
result, err := app.AcquireTokenByCredential(context.Background(), []string{"your_scope"})
if err != nil {
	log.Fatal(err)
}
```

## Auto detect region
``` go
app, err := confidential.New("your_client_id", credential,
		confidential.WithAuthority("your_authority"),
		confidential.WithAzureRegion(confidential.AutoDetectRegion()), 
		confidential.WithX5C())
if err != nil {
	log.Fatal(err)
}
result, err := app.AcquireTokenByCredential(context.Background(), []string{"your_scope"})
if err != nil {
	log.Fatal(err)
}

