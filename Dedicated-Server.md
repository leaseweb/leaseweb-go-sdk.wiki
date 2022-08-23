Fully manage your dedicated servers.

## List servers
**Return:** [`*DedicatedServers`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |
| `ip `                      | `string`   | `false`    |
| `macAddress`               | `string`   | `false`    |
| `site`                     | `string`   | `false`    |
| `privateRackId`            | `string`   | `false`    |
| `privateNetworkCapable`    | `string`   | `false`    |
| `privateNetworkEnabled`    | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.List()
    if err == nil {
        fmt.Println(result.Servers, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.List(offset, limit)
    if err == nil {
        fmt.Println(result.Servers, result.Metadata)
    }
}
```

## Get a server
**Return:** [`*DedicatedServer`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.Get("12345")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a server
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `payload`                  | `map[string]interface{}`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]interface{}{"reference": "database-server"}
    err := lswDedicatedServerApi.Update("12345", params)
    if err == nil {
        fmt.Println("Done!")
    }
}
```


## Get hardware information
**Return:** [`*DedicatedServerHardware`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L68), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-hardwareinfo
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetHardwareInformation("12345")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List Ips
**Return:** [`*Ips`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |
| `networkType `             | `string`   | `false`    |
| `version `                 | `string`   | `false`    |
| `nullRouted `              | `string`   | `false`    |
| `ips`                      | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ips-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListIps("server id")
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.ListIps("server id", offset, limit)
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}
```


## Get an Ip
**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `ip`                       | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ips-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetIp("server id", "127.0.0.1")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Update an Ip
**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `ip`                       | `int`      | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ips-put)      | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ips-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]string{"detectionProfile":"ADVANCED_LOW_UDP", "reverseLookup":"domain.example.com"}
    result, err := lswDedicatedServerApi.UpdateIp("server id", "127.0.0.1", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Null route an Ip
**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `ip`                       | `int`      | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ips-null
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.NullRouteAnIp("server id")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Remove null route an Ip
**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `ip`                       | `int`      | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ips-unnull
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.RemoveNullRouteAnIp("server id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List null route history
**Return:** [`*DedicatedServerNullRoutes`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L273), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-nullroutehistory
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListNullRouteHistory("server id")
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.ListNullRouteHistory("server id", offset, limit)
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}
```

## List network interfaces
**Return:** [`*DedicatedServerNetworkInterfaces`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L287), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-networkinterfaces-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListNetworkInterfaces("server id")
    if err == nil {
        fmt.Println(result.NetworkInterfaces, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.ListNetworkInterfaces("server id", offset, limit)
    if err == nil {
        fmt.Println(result.NetworkInterfaces, result.Metadata)
    }
}
```

## Close all network interfaces
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-networkinterfaces-close
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.CloseAllNetworkInterfaces("server id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Open all network interfaces
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-networkinterfaces-open
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.OpenAllNetworkInterfaces("server id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a network interface
**Return:** [`*DedicatedServerNetworkInterface`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L292), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `networkType`              | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-networkinterfaces-list-type
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetNetworkInterface("server id", "internal")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Close a network interface
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `networkType`              | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-networkinterfaces-close-type
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.CloseNetworkInterface("server id", "internal")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Open a network interface
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `networkType`              | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-networkinterfaces-open-type
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.OpenNetworkInterface("server id", "internal")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Delete server from private network
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `privateNetworkId`         | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-privatenetworks-delete
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.DeleteServerFromPrivateNetwork("server id", "private network id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Add server to private network
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `privateNetworkId`         | `string`   | `true`     |
| `linkSpeed`                | `int`      | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-privatenetworks-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.AddServerToPrivateNetwork("server id", "private network id", 100)
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Delete a dhcp reservation
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-leases-delete
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.DeleteDhcpReservation("server id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## List dhcp reservations
**Return:** [`*DedicatedServerDhcpReservations`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L301), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-leases-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListDhcpReservation("server id")
    if err == nil {
        fmt.Println(result.Leases, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 10
    result, err := lswDedicatedServerApi.ListDhcpReservation("server id", offset, limit)
    if err == nil {
        fmt.Println(result.Leases, result.Metadata)
    }
}
```

## Create a dhcp reservation
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-leases-post)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-leases-post
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]string{"bootfile":"file.txt", "hostname":"blah balh"}
    err := lswDedicatedServerApi.CreateDhcpReservation("server id", params)
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Cancel active job
**Return:** [`*DedicatedServerJob`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L330), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-cancelactivejob
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.CancelActiveJob("server id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Expire active job
**Return:** [`*DedicatedServerJob`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L330), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-expireactivejob
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ExpireActiveJob("server id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Lunch hardware scan
**Return:** [`*DedicatedServerJob`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L330), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `params`                   | [`map[string]interface{}`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-hardwarescan)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-hardwarescan
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]interface{}{"callbackUrl":"url.com", "powerCycle": false}
    result, err := lswDedicatedServerApi.LunchHardwareScan("server id", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Lunch installation
**Return:** [`*DedicatedServerJob`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L330), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `params`                   | [`map[string]interface{}`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-install)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-install
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]interface{}{"operatingSystemId":"operating system id"}
    result, err := lswDedicatedServerApi.LunchInstallation("server id", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Lunch ipmi rest
**Return:** [`*DedicatedServerJob`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L330), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `params`                   | [`map[string]interface{}`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ipmireset)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ipmireset
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]interface{}{"callbackUrl":"url.com"}
    result, err := lswDedicatedServerApi.LunchIpmiRest("server id", params)
    if err == nil {
        fmt.Println(result)
    }
}
```


## Lunch rescue mode
**Return:** [`*DedicatedServerJob`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L330), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `params`                   | [`map[string]interface{}`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-rescuemode)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-rescuemode
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]interface{}{"rescueImageId":"GRML"}
    result, err := lswDedicatedServerApi.LunchRescueMode("server id", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## List jobs
**Return:** [`*DedicatedServerJobs`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L325), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-jobs-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListJobs("server id")
    if err == nil {
        fmt.Println(result.Jobs, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 10
    result, err := lswDedicatedServerApi.ListJobs("server id", offset, limit)
    if err == nil {
        fmt.Println(result.Jobs, result.Metadata)
    }
}
```


## Get a job
**Return:** [`*DedicatedServerJob`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L330), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `jobId`                    | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-jobs-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetJob("server id", "job id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List credentials

**Return:** [`*Credentials`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L3), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name           | Type       | Required    |
|----------------|------------|-------------|
| `serverId`     | `string`   | `true`      |
| `offset`       | `int`      | `false`     |
| `limit`        | `int`      | `false`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-credentials-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListCredentials("server id")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 2, 10
    result, err := lswDedicatedServerApi.ListCredentials("server id", offset, limit)
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}
```

## Create a credential

**Return:** [`*Credential`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L8), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |
| `password`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-credentials-post
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.CreateCredential("server id", "OPERATING_SYSTEM", "admin", "admin pass")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List credentials by type

**Return:** [`*Credentials`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L3), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `offset`  | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-credentials-list-type
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListCredentialsByType("server id", "OPERATING_SYSTEM")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 2, 10
    result, err := lswDedicatedServerApi.ListCredentialsByType("server id", "OPERATING_SYSTEM", offset, limit)
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}
```

## Delete a credential

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-credentials-delete
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.DeleteCredential("network equipment id", "OPERATING_SYSTEM", "admin")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a credential

**Return:** [`*Credential`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L8), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-credentials-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetCredential("network equipment id", "OPERATING_SYSTEM", "admin")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a credential

**Return:** [`*Credential`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L8), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |
| `password`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-credentials-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.UpdateCredential("server id", "OPERATING_SYSTEM", "admin", "new pass")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get data traffic metrics

**Return:** [`*DataTrafficMetricsV1`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L100), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `serverId `       | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-metrics-datatraffic
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetDataTrafficMetrics("server id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetDataTrafficMetrics("server id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get bandwidth metrics

**Return:** [`*BandWidthMetric`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L95), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name              | Type       | Required  |
|-------------------|------------|-----------|
| `serverId `       | `string`   | `true`    |
| `granularity`     | `string`   | `false`   |
| `aggregation`     | `string`   | `false`   |
| `from`            | `string`   | `false`   |
| `to`              | `string`   | `false`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-metrics-bandwidth
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetBandWidthMetrics("server id")
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetBandWidthMetrics("server id", "HOUR", "SUM")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List bandwidth notification settings
**Return:** [`*BandWidthNotificationSettings`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L214), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-bandwidth-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListBandWidthNotificationSettings("server id")
    if err == nil {
        fmt.Println(result.Settings, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.ListBandWidthNotificationSettings("server id", offset, limit)
    if err == nil {
        fmt.Println(result.Settings, result.Metadata)
    }
}
```

## Create a bandwidth notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `frequency`                | `string`   | `true`     |
| `threshold`                | `string`   | `true`     |
| `unit`                     | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-bandwidth-post
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.CreateBandWidthNotificationSetting("server id", "DAILY", "1", "Gbps")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete a bandwidth notification setting
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-bandwidth-delete
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.DeleteBandWidthNotificationSetting("server id", "notification id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a bandwidth notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-bandwidth-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetBandWidthNotificationSetting("server id", "notification id")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Update a bandwidth notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-bandwidth-put)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-bandwidth-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]string{"frequency": "WEEKLY"}
    result, err := lswDedicatedServerApi.UpdateBandWidthNotificationSetting("server id", "notification id", params)
    if err == nil {
        fmt.Println(result)
    }
}
```



## List datatrrafic notification settings
**Return:** [`*DataTrafficNotificationSettings`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L219), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-datatraffic-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListDataTrafficNotificationSettings("server id")
    if err == nil {
        fmt.Println(result.Settings, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.ListDataTrafficNotificationSettings("server id", offset, limit)
    if err == nil {
        fmt.Println(result.Settings, result.Metadata)
    }
}
```

## Create a datatrrafic notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `frequency`                | `string`   | `true`     |
| `threshold`                | `string`   | `true`     |
| `unit`                     | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-datatraffic-post
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.CreateDataTrafficNotificationSetting("server id", "DAILY", "1", "Gbps")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Delete a datatrrafic notification setting
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-datatraffic-delete
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.DeleteDataTrafficNotificationSetting("server id", "notification id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get a datatrrafic notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-datatraffic-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetDataTrafficNotificationSetting("server id", "notification id")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Update a datatrrafic notification setting
**Return:** [`*NotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L224), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `notificationId`           | `string`   | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-datatraffic-put)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-notificationsettings-datatraffic-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]string{"frequency": "WEEKLY"}
    result, err := lswDedicatedServerApi.UpdateDataTrafficNotificationSetting("server id", "notification id", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Get DDOS notification settings
**Return:** [`*DdosNotificationSetting`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L209), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ddosnotificationsettings-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetDdosNotificationSetting("server id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update DDOS notification settings
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `serverId`                 | `string`   | `true`     |
| `params`                   | [`map[string]string`](https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ddosnotificationsettings-put)   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-ddosnotificationsettings-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    params := map[string]string{"nulling": "ENABLED"}
    err := lswDedicatedServerApi.UpdateDdosNotificationSetting("server id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```


## Power cycle server

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-powercycle
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.PowerCycleServer("server id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Power off server

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-poweroff
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.PowerOffServer("server id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```


## Power on server

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-poweron
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    err := lswDedicatedServerApi.PowerOnServer("server id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## Get power status

**Return:** [`*PowerStatus`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L255), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `serverId`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/servers-powerinfo
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetPowerStatus("server id")
    if err == nil {
        fmt.Println(result)
    }
}
```


## List operating systems
**Return:** [`*OperatingSystems`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L411), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |
| `controlPanelId`           | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/operatingsystems-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListOperatingSystems()
    if err == nil {
        fmt.Println(result.OperatingSystems, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.ListOperatingSystems(offset, limit)
    if err == nil {
        fmt.Println(result.OperatingSystems, result.Metadata)
    }
}
```

## Get an operating system
**Return:** [`*OperatingSystem`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L416), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `operatingSystemId`        | `string`   | `true`     |
| `controlPanelId`           | `string`   | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/operatingsystems-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.GetOperatingSystem("operating system id", "control panel id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## List control panels
**Return:** [`*ControlPanels`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L443), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |
| `operatingSystemId`        | `string`   | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/operatingsystems-controlpanels-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListControlPanels()
    if err == nil {
        fmt.Println(result.ControlPanels, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.ListControlPanels(offset, limit)
    if err == nil {
        fmt.Println(result.ControlPanels, result.Metadata)
    }
}
```


## List rescue images
**Return:** [`*RescueImages`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_server.go#L453), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                       | Type       | Required   |
|----------------------------|------------|------------|
| `offset`                   | `int`      | `false`    |
| `limit`                    | `int`      | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatedservers_v2.html#operation/rescueimages-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedServerApi"

func example1() {
    lswDedicatedServerApi := DedicatedServerApi{}
    result, err := lswDedicatedServerApi.ListRescueImages()
    if err == nil {
        fmt.Println(result.RescueImages, result.Metadata)
    }
}

func example2() {
    lswDedicatedServerApi := DedicatedServerApi{}
    offset, limit := 1, 20
    result, err := lswDedicatedServerApi.ListRescueImages(offset, limit)
    if err == nil {
        fmt.Println(result.RescueImages, result.Metadata)
    }
}
```