Get an overview of all your services. You can also cancel services via this API.

## List services

**Return:** [`*Services`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/services.go#L14), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type    | Required |
|----------|---------|----------|
| `offset` | `int`   | `false`  |
| `limit`  | `int`   | `false`  |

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

## List cancellation reasons

**Return:** [`*CancellationReasons`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/services.go#L42), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/services_v1.html#operation/services-cancel-reasons-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/ServicesApi"

func example1() {
    lswServicesApi := ServicesApi{}
    result, err := lswServicesApi.ListCancellationReasons()
    if err == nil {
        fmt.Println(result.CancellationReasons)
    }
}
```

## Get a service

**Return:** [`*Service`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/services.go#L19), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name         | Type     | Required |
|--------------|----------|----------|
| `service id` | `string` | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/services_v1.html#operation/services-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/ServicesApi"

func example1() {
    lswServicesApi := ServicesApi{}
    result, err := lswServicesApi.GetService("service id")
    if err == nil {
        fmt.Println(result)
    }
}
```

## Cancel a service

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name          | Type     | Required |
|---------------|----------|----------|
| `service id`  | `string` | `true`   |
| `reason`      | `string` | `true`   |
| `reason code` | `string` | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/services_v1.html#operation/services-cancel-post
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/ServicesApi"

func example1() {
    lswServicesApi := ServicesApi{}
    err := lswServicesApi.CancelService("service id", "I am scaling down", "CANCEL_OTHER")
    if err == nil {
        fmt.Println("Done!")
    }
}
```


## Uncancel a service

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name          | Type     | Required |
|---------------|----------|----------|
| `service id`  | `string` | `true`   |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/services_v1.html#operation/services-uncancel-post
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/ServicesApi"

func example1() {
    lswServicesApi := ServicesApi{}
    err := lswServicesApi.UncancelService("service id")
    if err == nil {
        fmt.Println("Done!")
    }
}
```