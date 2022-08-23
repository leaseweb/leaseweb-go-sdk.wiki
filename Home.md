Welcome to the leaseweb-go-sdk wiki!

## Generate your API Key
You can generate your API key at the [Customer Portal](https://secure.leaseweb.com/)


## Authenticate and make first call
In this example, you will know how to authenticate an API call and retrieve a list of dedicated servers you currently have at Leaseweb.

```golang
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/InitLeasewebClient"
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func authenticate() {
    InitLeasewebClient("api key here")
}

func authenticateAndGetDedicatedServers() {
    InitLeasewebClient("api key here")
    result, err := DedicatedServerApi{}.List()
    if err != nil {
        fmt.Println(result.Servers, result.Metadata)
    }
}
```