Fully manage your dedicated network equipment.

## List network equipment

**Return:** [`*DedicatedNetworkEquipments`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_network_equipment.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `offset` | `int`   | `false`  |
| `limit`  | `int`   | `false`  |
| `ip`  | `string`   | `false`  |
| `macAddress`  | `string`   | `false`  |
| `site`  | `string`   | `false`  |
| `privateRackId`  | `string`   | `false`  |
| `privateNetworkCapable`  | `string`   | `false`  |
| `privateNetworkEnabled`  | `string`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-list
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.List()
    if err == nil {
        fmt.Println(result.NetworkEquipments, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.DedicatedNetworkEquipmentApi{}.List(offset, limit)
    if err == nil {
        fmt.Println(result.NetworkEquipments, result.Metadata)
    }
}
```

## Get a network equipment

**Return:** [`*DedicatedNetworkEquipment`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_network_equipment.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                   | Type       | Required |
|------------------------|------------|----------|
| `networkEquipmentId`   | `string`   | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-get
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.Get("network equipment id")
    if err == nil {
        fmt.Println(result)
    }
}
```


## Update a network equipment

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                   | Type       | Required |
|------------------------|------------|----------|
| `networkEquipmentId`   | `string`   | `true`   |
| `reference`            | `string`   | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-put
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedNetworkEquipmentApi{}.Update("network equipment id", "new reference")
    if err == nil {
        fmt.Println("Done!")
    }
}
```

## List Ips

**Return:** [`*Ips`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `networkEquipmentId`  | `string`   | `true`  |
| `offset`  | `int`   | `false`  |
| `limit`  | `int`   | `false`  |
| `networkType `  | `string`   | `false`  |
| `version `  | `string`   | `false`  |
| `ips `  | `string`   | `false`  |
| `nullRouted `  | `string`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-ips-list
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.ListIps("network equipment id")
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.DedicatedNetworkEquipmentApi{}.ListIps("network equipment id", offset, limit)
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}
```


## Get an Ip

**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `networkEquipmentId`  | `string`   | `true`  |
| `ip`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-ips-get
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.GetIp("network equipment id", "127.0.0.1")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update an Ip

**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `networkEquipmentId`  | `string`   | `true`  |
| `ip`  | `string`   | `true`  |
| [`payload`](https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-ips-put)  | `map[string]string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-ips-put
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    params := map[string]string{"detectionProfile": "ADVANCED_LOW_UDP", "reverseLookup": "domain.example.com"}
    result, err := LSW.DedicatedNetworkEquipmentApi{}.UpdateIp("network equipment id", "127.0.0.1", params)
    if err == nil {
        fmt.Println(result)
    }
}
```

## Null route an Ip

**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `networkEquipmentId`  | `string`   | `true`  |
| `ip`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-ips-null
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.NullRouteAnIp("network equipment id", "127.0.0.1")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Remove null route an Ip

**Return:** [`*Ip`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L20), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `networkEquipmentId`  | `string`   | `true`  |
| `ip`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-ips-unnull
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.RemoveNullRouteAnIp("network equipment id", "127.0.0.1")
    if err == nil {
        fmt.Println(result)
    }
}
```


## List null routes

**Return:** [`*NullRoutes`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L70), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `networkEquipmentId`  | `string`   | `true`  |
| `offset`  | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-nullroutehistory
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.ListNullRoutes("network equipment id")
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.DedicatedNetworkEquipmentApi{}.ListNullRoutes("network equipment id", offset, limit)
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}
```

## List credentials

**Return:** [`*Credentials`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/shared_type.go#L3), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `networkEquipmentId`  | `string`   | `true`  |
| `offset`  | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-credentials-list
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.ListCredentials("network equipment id")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.DedicatedNetworkEquipmentApi{}.ListCredentials("network equipment id", offset, limit)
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
| `networkEquipmentId`  | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |
| `password`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-credentials-post
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.CreateCredential("network equipment id", "OPERATING_SYSTEM", "admin", "admin pass")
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
| `networkEquipmentId`  | `string`   | `true`  |
| `type`  | `string`   | `true`  |
| `offset`  | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-credentials-list-type
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.ListCredentialsByType("network equipment id", "OPERATING_SYSTEM")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    offset, limit := 2, 10
    result, err := LSW.DedicatedNetworkEquipmentApi{}.ListCredentialsByType("network equipment id", "OPERATING_SYSTEM", offset, limit)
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
| `networkEquipmentId`  | `string`   | `true`  |
| `type`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-credentials-delete
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedNetworkEquipmentApi{}.DeleteCredential("network equipment id", "OPERATING_SYSTEM", "admin")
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
| `networkEquipmentId`  | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-credentials-get
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.GetCredential("network equipment id", "OPERATING_SYSTEM", "admin")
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
| `networkEquipmentId`  | `string`   | `true`  |
| `credentialType`  | `string`   | `true`  |
| `username`  | `string`   | `true`  |
| `password`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-credentials-put
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.UpdateCredential("network equipment id", "OPERATING_SYSTEM", "admin", "new pass")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Power cycle server

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `networkEquipmentId`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-powercycle
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedNetworkEquipmentApi{}.PowerCycleServer("network equipment id")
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
| `networkEquipmentId`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-poweroff
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedNetworkEquipmentApi{}.PowerOffServer("network equipment id")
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
| `networkEquipmentId`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-poweron
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.DedicatedNetworkEquipmentApi{}.PowerOnServer("network equipment id")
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
| `networkEquipmentId`  | `string`   | `true`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-powerinfo
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.DedicatedNetworkEquipmentApi{}.GetPowerStatus("network equipment id")
    if err == nil {
        fmt.Println(result)
    }
}
```