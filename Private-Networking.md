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

## Create a private network
**Return:** [`*PrivateNetwork`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L190), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type      | Required   |
|----------|-----------|------------|
| `name`   | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privatenetworks_v2.html#operation/post/privateNetworks
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateNetworkingApi"

func example1() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    result, err := lswPrivateNetworkingApi.CreatePrivateNetwork("private network name")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get a private network
**Return:** [`*PrivateNetwork`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L190), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type      | Required   |
|----------|-----------|------------|
| `id`     | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privatenetworks_v2.html#operation/get/privateNetworks/{privateNetworkId}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateNetworkingApi"

func example1() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    result, err := lswPrivateNetworkingApi.GetPrivateNetwork("private network id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a private network
**Return:** [`*PrivateNetwork`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L190), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type      | Required   |
|----------|-----------|------------|
| `id`     | `string`  | `true`     |
| `name`   | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privatenetworks_v2.html#operation/put/privateNetworks/{privateNetworkId}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateNetworkingApi"

func example1() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    result, err := lswPrivateNetworkingApi.UpdatePrivateNetwork("private network id", "new name")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete a private network
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type      | Required   |
|----------|-----------|------------|
| `id`     | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privatenetworks_v2.html#operation/delete/privateNetworks/{privateNetworkId}
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateNetworkingApi"

func example1() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    err := lswPrivateNetworkingApi.DeletePrivateNetwork("private network id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## List dhcp reservations
**Return:** [`*DhcpReservations`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/private_networking.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type   | Required   |
|----------|--------|------------|
| `privateNetworkId` | `string`  | `true`    |
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privatenetworks_v2.html#operation/dhcp-reservations-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateNetworkingApi"

func example1() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    result, err := lswPrivateNetworkingApi.ListDhcpReservations("private network id")
    if err == nil {
        fmt.Println(result.DhcpReservations, result.Metadata)
    }
}

func example2() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    offset, limit := 1, 20
    result, err := lswPrivateNetworkingApi.ListDhcpReservations("private network id", offset, limit)
    if err == nil {
        fmt.Println(result.DhcpReservations, result.Metadata)
    }
}
```

## Create a dhcp reservation
**Return:** [`*DhcpReservation`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/private_networking.go#L23), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type   | Required   |
|----------|--------|------------|
| `privateNetworkId` | `string`  | `true`    |
| `ip` | `string`  | `true`    |
| `mac`  | `string`  | `true`    |
| `sticky`  | `bool`  | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privatenetworks_v2.html#operation/dhcp-reservations-post
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateNetworkingApi"

func example1() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    result, err := lswPrivateNetworkingApi.CreateDhcpReservation("private network id", "127.0.0.1", "D8:87:03:52:0A:0F", true)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete a dhcp reservation
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type      | Required   |
|----------|-----------|------------|
| `privateNetworkId ` | `string`  | `true`     |
| `ip `     | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/privatenetworks_v2.html#operation/dhcp-reservations-delete
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/PrivateNetworkingApi"

func example1() {
    lswPrivateNetworkingApi := PrivateNetworkingApi{}
    err := lswPrivateNetworkingApi.DeleteDhcpReservation("private network id", "127.0.0.1")
    if err == nil {
        fmt.Println("Done!")
    }
}
```