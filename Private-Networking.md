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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateNetworkingApi{}.ListPrivateNetworks()
    if err == nil {
        fmt.Println(result.PrivateNetworks, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.PrivateNetworkingApi{}.ListPrivateNetworks(offset, limit)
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateNetworkingApi{}.CreatePrivateNetwork("private network name")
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateNetworkingApi{}.GetPrivateNetwork("private network id")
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateNetworkingApi{}.UpdatePrivateNetwork("private network id", "new name")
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.PrivateNetworkingApi{}.DeletePrivateNetwork("private network id")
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateNetworkingApi{}.ListDhcpReservations("private network id")
    if err == nil {
        fmt.Println(result.DhcpReservations, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.PrivateNetworkingApi{}.ListDhcpReservations("private network id", offset, limit)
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.PrivateNetworkingApi{}.CreateDhcpReservation("private network id", "127.0.0.1", "D8:87:03:52:0A:0F", true)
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
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.PrivateNetworkingApi{}.DeleteDhcpReservation("private network id", "127.0.0.1")
    if err == nil {
        fmt.Println("Done!")
    }
}
```