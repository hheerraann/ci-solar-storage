# How much value does a one-hour battery add?

## Hold the site constant

The model uses 35,040 quarter-hour load observations from a commercial site in southern China. The imported profile covers all of 2025. PV generation is modeled from a site-specific solar profile scaled to the specified first-year yield. The grid price series follows a bundled Guangdong time-of-use tariff schedule.

Both designs use the same load, 1 MWp PV array, tariff assumptions, 25-year analysis period and 8% project discount rate. The PV-only reference comes from the sizing tool, which removes battery investment, maintenance and replacement costs. The combined case uses the saved project’s own operating and commercial assumptions.

## Separate solar shifting from grid arbitrage

The battery can deliver its rated 250 kW for one hour on a nameplate basis. Usable energy is lower once operating limits and losses apply. Surplus PV takes priority. The battery can also charge from the grid at low prices and discharge against residual site load at higher prices.

| Year 1 measurement | Model result |
| --- | ---: |
| PV generation available | 1,031.70 MWh |
| PV energy delivered via storage | 30.34 MWh |
| Total discharge from both sources | 74.34 MWh |
| Additional demand charge savings | CNY 0 |

Only the PV-sourced portion of discharge counts toward solar self-consumption. Counting all battery discharge would overstate the increase. Dividing the additional 30.34 MWh by available PV generation explains the **2.94 percentage point** gain.

## Compare cash flows

| After-tax return | PV only | PV + storage |
| --- | ---: | ---: |
| Project IRR | 9.93% | 10.00% |
| Equity IRR including shareholder support | 13.38% | 13.58% |
| Shareholder IRR | 12.12% | 12.22% |

The project measure excludes financing. The equity measure tracks when cash becomes available after financing and tax. Shareholder IRR reflects when contributions, loans, repayments and distributions actually occur.

At the same discount rate, project NPV rises from CNY 369.8 thousand to CNY 418.3 thousand. The incremental NPV is approximately CNY 48.5 thousand. The small change in project IRR compares two entire systems. It does not measure the battery’s standalone IRR.

## Checks and limitations

Both runs passed the model’s nine annual reconciliation checks across construction and 25 operating years. Neither run reported simultaneous imports and exports. These internal checks cannot establish the accuracy of generation estimates, billing assumptions or contract terms.

The next tests would narrow the tariff spread, vary the timing of replacement and compare smaller batteries. Published values are rounded. Raw profiles, source files, site identifiers and the executable model are withheld.
