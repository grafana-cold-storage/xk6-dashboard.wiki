*This page is about configuration customization.*

The long-term goal is to eliminate the need for customization. Many features have already been created that partially make customization unnecessary (foldable sections, gRPC, browser, WebSockets charts). Until the development reaches this long-term goal, it is possible to customize the dashboard configuration.

> [!Warning]
> The customization of the configuration is not an official dashboard feature, use at your own risk. It is possible that the customization changes in a way that is not backward compatible.

## Example

The example below defines a tab named `Custom`, inside it a collapsible section named `Sample Section`, inside it a panel named  ̇`Sample Panel`. The panel is full width and displays three metrics.

```js
export default function (config) {
  const tab = new TabBuilder(config);

  tab("Custom", ({ section }) => {
    section("Sample Section", ({ panel }) => {
      panel("Sample Panel", ({ panel, serie }) => {
        panel.summary = "Example full width panel";
        panel.fullWidth = true;

        serie("http_reqs[?!tags && rate]", "Request Rate");
        serie("http_req_duration[?!tags && p95]", "Request Duration p(95)");
        serie("http_req_failed[?!tags && rate ]", "Request Failed");
      });
    });
  });

  return config;
}

// The helper code follows, which is not displayed for readability.
```

The full example can be downloaded from the [.dashboard.js](.dashboard.js) file. Dashboard customization helpers can be downloaded from the [dot-dashboard-helpers.js](dot-dashboard-helpers.js) file.

