View your account information and manage your contacts. 

## Get a customer account

**Return:** [`*CustomerAccount`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L15), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/account-details-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    result, err := lswCustomerAccountApi.GetCustomerAccount()
    if err == nil {
        fmt.Println(result)
    }
}
```

## Update a customer account

**Return:** [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name      | Type       | Required  |
|-----------|------------|-----------|
| `address` | [`Address`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/customer_account.go#L22)  | `true`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/customeraccount-api.html#operation/account-details-update-put
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/CustomerAccountApi"

func example1() {
    lswCustomerAccountApi := CustomerAccountApi{}
    err := lswCustomerAccountApi.UpdateCustomerAccount(Address{"City": "Amsterdam"})
    if err == nil {
        fmt.Println("Done!")
    }
}
```
