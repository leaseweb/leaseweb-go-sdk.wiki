List and update your OpenVPN profiles to connect securely to your infrastructure.

## List OpenVPN profiles
**Return:** [`*RemoteManagementProfiles`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/remote_management.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type   | Required   |
|----------|--------|------------|
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/remotemanagement_v2.html#operation/get/remoteManagement/profiles
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    result, err := LSW.RemoteManagementApi{}.ListProfiles()
    if err == nil {
        fmt.Println(result.Profiles, result.Metadata)
    }
}

func example2() {
    offset, limit := 1, 20
    result, err := LSW.RemoteManagementApi{}.ListProfiles(offset, limit)
    if err == nil {
        fmt.Println(result.Profiles, result.Metadata)
    }
}
```

## Change OpenVPN credentials
**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name        | Type      | Required   |
|-------------|-----------|------------|
| `password ` | `string`  | `true`     |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/remotemanagement_v2.html#operation/post/remoteManagement/changeCredentials
import LSW "github.com/majidkarimizadeh/leaseweb-go-sdk"

func example1() {
    err := LSW.RemoteManagementApi{}.ChangeCredentials("new password")
    if err == nil {
        fmt.Println("Done!")
    }
}
```