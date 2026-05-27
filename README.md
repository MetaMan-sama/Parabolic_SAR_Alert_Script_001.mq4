# 🔵 Parabolic SAR Crossover Alert — `Parabolic_SAR_Alert_Script_001.mq4`

> **MQL4 Script for MetaTrader 4**  
> Monitors price crossovers relative to Parabolic SAR dots and fires real-time alerts for bullish and bearish trend reversals.

---

## Overview

The Parabolic SAR (Stop and Reverse) is a trend-following indicator that places dots above or below price, accelerating toward the price as a trend matures. When price crosses through the SAR dots, it signals a potential **trend reversal**.

This script runs continuously in the background, polling every 60 seconds, and fires configurable alerts the moment price crosses above or below the Parabolic SAR — giving traders timely notification to act on potential entry or exit signals.

---

## How It Works

The script tracks a boolean state (`WasAbove`) representing whether the previous close was above or below the SAR:

| Transition | Signal |
|---|---|
| Price was above SAR → now **below** SAR | **Bearish Reversal** alert fired |
| Price was below SAR → now **above** SAR | **Bullish Reversal** alert fired |

SAR values are calculated using MT4's built-in `iSAR()` function with the configurable `Step` (acceleration factor) and `Maximum` (maximum acceleration cap) parameters.

The polling loop runs every `Sleep(60000)` — once per minute — until MT4 stops or the script is terminated.

---

## Input Parameters

| Parameter | Default | Type | Description |
|---|---|---|---|
| `TradeSymbol` | `"EURUSD"` | string | Symbol to monitor |
| `Timeframe` | `PERIOD_H1` | ENUM_TIMEFRAMES | Chart timeframe for analysis |
| `Step` | `0.02` | double | SAR acceleration factor (sensitivity) |
| `Maximum` | `0.2` | double | SAR maximum acceleration cap |
| `EnableAlerts` | `true` | bool | Trigger MT4 sound alerts |
| `EnableEmail` | `false` | bool | Send email notifications |
| `EnablePush` | `false` | bool | Send push notifications to mobile |

---

## Alert Signals

```
Bullish Reversal detected on EURUSD (Timeframe: PERIOD_H1)
SAR Value: 1.08245
```
```
Bearish Reversal detected on EURUSD (Timeframe: PERIOD_H1)
SAR Value: 1.09120
```

All alerts are simultaneously logged to the MT4 **Experts journal** via `Print()`.

---

## Installation

1. Copy `Parabolic_SAR_Alert_Script_001.mq4` to:
   ```
   MetaTrader 4/MQL4/Scripts/
   ```
2. Restart MT4 or right-click **Navigator** → **Refresh**
3. Drag the script onto the chart you want to monitor
4. Configure inputs in the dialog and click **OK**

> **Note:** The script runs as a continuous background process. To stop it, use the script's close button or restart the chart.

---

## SAR Parameter Guide

The two key SAR parameters control sensitivity:

| Parameter | Lower Value | Higher Value |
|---|---|---|
| `Step` | Slower, fewer signals, less whipsaw | Faster, more signals, more whipsaw |
| `Maximum` | SAR accelerates slowly, stays wider | SAR caps acceleration earlier, tighter |

**Recommended presets by trading style:**

| Style | Step | Maximum |
|---|---|---|
| Default (Wilder) | `0.02` | `0.20` |
| More sensitive (scalping) | `0.03` | `0.30` |
| Less sensitive (swing) | `0.01` | `0.15` |

---

## Notification Setup

| Channel | Requirement |
|---|---|
| Sound Alert | MT4 running, `EnableAlerts = true` |
| Email | SMTP configured in MT4 → Tools → Options → Email |
| Push | MetaQuotes ID set in MT4 → Tools → Options → Notifications |

---

## Requirements

- MetaTrader 4 (Build 600+)
- `#property strict` compliance (enforced)
- MT4 must remain running for continuous monitoring

---

## Use Cases

- Automated trend reversal notifications without watching the screen
- Parabolic SAR-based entry and exit alerts for manual traders
- Multi-symbol monitoring by running the script on multiple charts simultaneously
- Combine with EMA or MACD for trend-confirmation filtered entries

---

## Disclaimer

This script is provided for **educational and informational purposes only**. Parabolic SAR crossovers generate false signals in sideways/choppy markets. Always validate with additional context before trading. Test on a demo account before live use.

---

## License

MIT License — free to use, modify, and distribute with attribution.
