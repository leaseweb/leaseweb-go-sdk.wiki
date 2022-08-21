Create private networks, add and remove servers with this API.


## List private networks
**Return:** [`*PrivateNetworks`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/private_networking.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type   | Required   |
|----------|--------|------------|
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privatenetworks_v2.html#operation/get/privateNetworks
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateNetworkingApi"

func example1() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    result, err := lswPrivateNetworkingApi.ListPrivateNetworks()
    if err == nil {
        fmt.Println(result.PrivateNetworks, result.Metadata)
    }
}

func example2() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    offset, limit := 1, 20
    result, err := lswPrivateNetworkingApi.ListPrivateNetworks(offset, limit)
    if err == nil {
        fmt.Println(result.PrivateNetworks, result.Metadata)
    }
}
```