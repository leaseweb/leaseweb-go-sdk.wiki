Welcome to the leaseweb-go-sdk wiki!

## Generate your API Key
You can generate your API key at the [Customer Portal](https://secure.leaseweb.com/)


## Authenticate and make first call
In this example, you will know how to authenticate an API call and retrieve a list of dedicated servers you currently have at Leaseweb.

```golang
import LSW "github.com/LeaseWeb/leaseweb-go-sdk"
import "context"

func authenticate() {
    LSW.InitLeasewebClient("api key here")
}

func authenticateAndGetDedicatedServers() {
    LSW.InitLeasewebClient("api key here")
    ctx := context.Background()
    result, err := LSW.DedicatedServerApi{}.List(ctx)
    if err == nil {
        fmt.Println(result)
    }
}
```