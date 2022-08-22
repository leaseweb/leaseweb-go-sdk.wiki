Fully manage your dedicated network equipment.

## List network equipment

**Return:** [`*NetworkEquipments`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_network_equipment.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.List()
    if err == nil {
        fmt.Println(result.NetworkEquipments, result.Metadata)
    }
}

func example2() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    offset, limit := 2, 10
    result, err := lswDedicatedNetworkEquipmentApi.List(offset, limit)
    if err == nil {
        fmt.Println(result.NetworkEquipments, result.Metadata)
    }
}
```

## Get a network equipment

**Return:** [`*NetworkEquipment`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_network_equipment.go#L18), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                   | Type       | Required |
|------------------------|------------|----------|
| `networkEquipmentId`   | `string`   | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.Get("network equipment id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    err := lswDedicatedNetworkEquipmentApi.Update("network equipment id", "new reference")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.ListIps("network equipment id")
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}

func example2() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    offset, limit := 2, 10
    result, err := lswDedicatedNetworkEquipmentApi.ListIps("network equipment id", offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.GetIp("network equipment id", "127.0.0.1")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    params := map[string]string{"detectionProfile": "ADVANCED_LOW_UDP", "reverseLookup": "domain.example.com"}
    result, err := lswDedicatedNetworkEquipmentApi.UpdateIp("network equipment id", "127.0.0.1", params)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.NullRouteAnIp("network equipment id", "127.0.0.1")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.RemoveNullRouteAnIp("network equipment id", "127.0.0.1")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.ListNullRoutes("network equipment id")
    if err == nil {
        fmt.Println(result.NullRoutes, result.Metadata)
    }
}

func example2() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    offset, limit := 2, 10
    result, err := lswDedicatedNetworkEquipmentApi.ListNullRoutes("network equipment id", offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.ListCredentials("network equipment id")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    offset, limit := 2, 10
    result, err := lswDedicatedNetworkEquipmentApi.ListCredentials("network equipment id", offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.CreateCredential("network equipment id", "OPERATING_SYSTEM", "admin", "admin pass")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.ListCredentialsByType("network equipment id", "OPERATING_SYSTEM")
    if err == nil {
        fmt.Println(result.Credentials, result.Metadata)
    }
}

func example2() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    offset, limit := 2, 10
    result, err := lswDedicatedNetworkEquipmentApi.ListCredentialsByType("network equipment id", "OPERATING_SYSTEM", offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    err := lswDedicatedNetworkEquipmentApi.DeleteCredential("network equipment id", "OPERATING_SYSTEM", "admin")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.GetCredential("network equipment id", "OPERATING_SYSTEM", "admin")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.UpdateCredential("network equipment id", "OPERATING_SYSTEM", "admin", "new pass")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    err := lswDedicatedNetworkEquipmentApi.PowerCycleServer("network equipment id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    err := lswDedicatedNetworkEquipmentApi.PowerOffServer("network equipment id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    err := lswDedicatedNetworkEquipmentApi.PowerOnServer("network equipment id")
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.GetPowerStatus("network equipment id")
    if err == nil {
        fmt.Println(result)
    }
}
```