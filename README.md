# C&I Solar + Storage Investment Model

**What does a one-hour battery add to a 1 MWp rooftop solar project?**

I used a year of 15-minute load data to compare two designs for a commercial site in southern China. With a 250 kW / 250 kWh battery, the site used more of its solar generation. The after-tax project IRR rose by just **0.075 percentage points**, calculated before rounding.

![PV self-consumption increases from 82.54% to 85.48%. Project NPV increases from CNY 369.8 thousand to CNY 418.3 thousand.](comparison.svg)

| Model output | PV only | PV + storage |
| --- | ---: | ---: |
| Year 1 PV self-consumption | 82.54% | 85.48% |
| After-tax project IRR | 9.93% | 10.00% |
| Project NPV at 8% (CNY thousand) | 369.8 | 418.3 |

The battery shifts surplus PV to later hours and can charge from the grid when prices are low. Its modeled contribution to project NPV is about **CNY 48.5 thousand**. I would test how much of that margin survives a narrower tariff spread or an earlier battery replacement.

[Read the case study](CASE_STUDY.md) · [中文项目介绍](README.zh-CN.md) · [Rights and feedback](NOTICE.md)

## What the model does

- Replays load, PV output, grid purchases and battery dispatch over 35,040 intervals.
- Compares bills and cash flows with and without storage.
- Separates project returns from cash available to equity and actual shareholder receipts.
- Tests battery size, PV cost and the value of self-consumed electricity.

This repository presents a de-identified case study. The implementation, original site files and commercial terms remain private. The results are scenario estimates, not independently verified operating performance.

**Feedback welcome.** Which assumption would you test first, and why? Please keep confidential site information out of Issues.
