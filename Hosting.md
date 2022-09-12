Manage your domain DNS records and e-mail addresses, aliases and more. Version 1 only supports managing DNS records.


## List Domains

**Return:** [`*HostingDomains`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/hosting.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name                | Type           | Required            |
|---------------------|----------------|---------------------|
| `offset`            | `int`          | `false`             |
| `limit`             | `int`          | `false`             |
| `type`              | `string`       | `false`             |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/domains_v2.html#operation/get/domains
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.Hosting{}.ListDomains()
    if err == nil {
        fmt.Println(result.Domains, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.Hosting{}.ListDomains(offset, limit)
    if err == nil {
        fmt.Println(result.Domains, result.Metadata)
    }
}
```
