Fully manage your dedicated network equipment.

## List network equipment

**Return:** [`*NetworkEquipments`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/dedicated_network_equipment.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `offset` | `int`   | `false`  |
| `limit`  | `int`   | `false`  |
| `limit`  | `string`   | `false`  |
| `limit`  | `string`   | `false`  |
| `limit`  | `string`   | `false`  |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/services_v1.html#operation/services-list-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/ServicesApi"

func example1() {
    lswServicesApi := ServicesApi{}
    result, err := lswServicesApi.ListServices()
    if err == nil {
        fmt.Println(result.Services, result.Metadata)
    }
}

func example2() {
    lswServicesApi := ServicesApi{}
    offset, limit := 2, 10
    result, err := lswServicesApi.ListServices(offset, limit)
    if err == nil {
        fmt.Println(result.Services, result.Metadata)
    }
}
```