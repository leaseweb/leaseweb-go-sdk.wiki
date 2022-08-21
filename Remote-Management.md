List and update your OpenVPN profiles to connect securely to your infrastructure.

## List OpenVPN profiles
**Return:** [`*Profiles`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/remote_management.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name     | Type   | Required   |
|----------|--------|------------|
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/remotemanagement_v2.html#operation/get/remoteManagement/profiles
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/RemoteManagementApi"

func example1() {
    lswRemoteManagementApi := RemoteManagementApi{}
    result, err := lswRemoteManagementApi.ListProfiles()
    if err == nil {
        fmt.Println(result.Profiles, result.Metadata)
    }
}

func example2() {
    lswRemoteManagementApi := RemoteManagementApi{}
    offset, limit := 1, 20
    result, err := lswRemoteManagementApi.ListProfiles(offset, limit)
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
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/RemoteManagementApi"

func example1() {
    lswRemoteManagementApi := RemoteManagementApi{}
    err := lswRemoteManagementApi.ChangeCredentials("new password")
    if err == nil {
        fmt.Println("Done!")
    }
}
```