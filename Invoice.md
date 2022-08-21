Get your invoice data with this Invoice API. 

## List Invoices
Return an overview of all the invoices for the customer.

**Return:** [`*Invoices`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/invoice.go#L56), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type | Required |
|--------|------|----------|
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |

**Example:**
```golang
// https://developer.leaseweb.com/api-docs/invoice_v1.html#operation/invoices-list-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/InvoiceApi"

func example1() {
    lswInvoiceApi := InvoiceApi{}
    result, err := lswInvoiceApi.ListInvoices()
    if err == nil {
        fmt.Println(result.Invoices, result.Metadata)
    }
}

func example2() {
    lswInvoiceApi := InvoiceApi{}
    offset, limit := 1, 20
    result, err := lswInvoiceApi.ListInvoices(offset, limit)
    if err == nil {
        fmt.Println(result.Invoices, result.Metadata)
    }
}
```


## Get ProForma
Return an overview of contract items that will be invoiced as of the 1st of the upcoming month.

**Return:** [`*ProForma`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/invoice.go#L61), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name   | Type | Required |
|--------|------|----------|
| `offset` | `int`  | `false`    |
| `limit`  | `int`  | `false`    |

**Example:**

```golang
// https://developer.leaseweb.com/api-docs/invoice_v1.html#operation/proforma-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/InvoiceApi"

func example1() {
    lswInvoiceApi := InvoiceApi{}
    result, err := lswInvoiceApi.GetProForma()
    if err == nil {
        fmt.Println(result)
    }
}

func example2() {
    lswInvoiceApi := InvoiceApi{}
    offset, limit := 1, 20
    result, err := lswInvoiceApi.GetProForma(offset, limit)
    if err == nil {
        fmt.Println(result)
    }
}
```


## Get Invoice
Return a single invoice for the customer.

**Return:** [`*Invoice`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/invoice.go#L13), [`LeasewebError`](https://github.com/majidkarimizadeh/leaseweb-go-sdk/blob/master/rest.go#L21)

**Arguments:**
| Name      | Type    | Required |
|-----------|---------|----------|
| `invoiceId` | `string`  | `true`     | 

**Example:**

```golang
// https://developer.leaseweb.com/api-docs/invoice_v1.html#operation/invoices-get
import "github.com/majidkarimizadeh/leaseweb-go-sdk/leaseweb/InvoiceApi"

func example1() {
    lswInvoiceApi := InvoiceApi{}
    result, err := lswInvoiceApi.GetInvoice("invoice id")
    if err == nil {
        fmt.Println(result)
    }
}
```