# API keys

The key methods report whether a key can take requests, read or change its limits and export its usage. All of them except `KeyAvailability()` need a [Management Key](https://docs.ideal-postcodes.co.uk/docs/sdks/go/setup#management-key), passed with `WithManagementKey()`.

## Key status
Call `KeyAvailability()`. It needs no credentials and costs nothing, so it suits a health check.

```go title="availability.go"
package main

import (
	"context"
	"fmt"
	"log"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test")
	res, err := client.KeyAvailability(context.Background(), "ak_test")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("available:", res.Result.Available)
	for _, country := range res.Result.Contexts {
		fmt.Println(country.ISO3)
	}
}
```

`Available` is `false` when the key has no lookups left, has hit a daily limit or is called from a URL it does not allow. `Contexts` lists the countries the key can search.

## Remaining lookups
`KeyDetails()` returns `LookupsRemaining`, the daily, monthly and per-IP limits, allowed URLs, notification settings and datasets. A limit that is not set is nil.

```go title="details.go"
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test",
		idealpostcodes.WithManagementKey(os.Getenv("IDPC_MANAGEMENT_KEY")))
	res, err := client.KeyDetails(context.Background(), "ak_test")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(res.Result.LookupsRemaining, "lookups left")
	if limit := res.Result.DailyLimit.Limit; limit != nil {
		fmt.Println("daily limit", *limit)
	}
}
```

## Limits
Call `UpdateKeyDetails()` with only the settings to change. Fields left nil are not sent, and the rest stay as they are.

```go title="update.go"
package main

import (
	"context"
	"log"
	"os"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	client := idealpostcodes.NewClient("ak_test",
		idealpostcodes.WithManagementKey(os.Getenv("IDPC_MANAGEMENT_KEY")))
	_, err := client.UpdateKeyDetails(context.Background(), "ak_test", idealpostcodes.UpdateKeyDetailsBody{
		DailyLimit:  &idealpostcodes.UpdateKeyDetailsDailyLimit{Limit: idealpostcodes.Value(1000)},
		AllowedURLs: new([]string{"https://www.example.com"}),
	})
	if err != nil {
		log.Fatal(err)
	}
}
```

The nested settings (`DailyLimit`, `MonthlyLimit`, `IndividualLimit`, `Notifications`, `Datasets`) are structs, and a nil one is left out. Each `Limit` is a `Nullable[int]`: leave it unset to keep the current limit, set `idealpostcodes.Value(1000)` to change it or `idealpostcodes.Null[int]()` to remove it. `new([]string{})` removes the URL restriction and `&idealpostcodes.UpdateKeyDetailsNotifications{Enabled: new(false)}` stops notification emails. See [`UpdateKeyDetails()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/update-key-details) for every field.

## Usage export
`KeyUsage()` returns totals and a daily breakdown. `KeyLogs()` returns each billable lookup as CSV text. Both take `Start` and `End` as `time.Time`.

```go title="usage.go"
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"time"

	idealpostcodes "go.ideal-postcodes.co.uk/sdk"
)

func main() {
	ctx := context.Background()
	client := idealpostcodes.NewClient("ak_test",
		idealpostcodes.WithManagementKey(os.Getenv("IDPC_MANAGEMENT_KEY")))
	now := time.Now()
	start, end := now.AddDate(0, 0, -7), now

	usage, err := client.KeyUsage(ctx, "ak_test", &idealpostcodes.KeyUsageParams{Start: start, End: end})
	if err != nil {
		log.Fatal(err)
	}
	for _, day := range usage.Result.DailyCount {
		fmt.Printf("%s: %d\n", day.Date, day.Count)
	}

	logs, err := client.KeyLogs(ctx, "ak_test", &idealpostcodes.KeyLogsParams{Start: start, End: end})
	if err != nil {
		log.Fatal(err)
	}
	if err := os.WriteFile("lookups.csv", []byte(logs), 0o644); err != nil {
		log.Fatal(err)
	}
}
```

Set `Licensee` in the same params to report one [licensee's](https://docs.ideal-postcodes.co.uk/docs/sdks/go/licensees) usage.

## Saved configs
A config is a named JSON string stored against your key, such as the settings for a WooCommerce or Magento plugin. `ListConfigs()`, `CreateConfig()`, `UpdateConfig()` and `DeleteConfig()` need the Management Key. `RetrieveConfig()` needs no credentials, so an integration can read its own config at runtime. See [`CreateConfig()`](https://docs.ideal-postcodes.co.uk/docs/sdks/go/endpoints/create-config) for the body.
