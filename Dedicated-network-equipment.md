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
| `limit`  | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/dedicatednetworkequipments_v2.html#operation/networkEquipments-ips-list
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/DedicatedNetworkEquipmentApi"

func example1() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    result, err := lswDedicatedNetworkEquipmentApi.ListIps()
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}

func example2() {
    lswDedicatedNetworkEquipmentApi := DedicatedNetworkEquipmentApi{}
    offset, limit := 2, 10
    result, err := lswDedicatedNetworkEquipmentApi.ListIps(offset, limit)
    if err == nil {
        fmt.Println(result.Ips, result.Metadata)
    }
}
```