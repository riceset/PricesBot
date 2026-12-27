<h1 align="center">PricesBot</h1>

<p align="center"><b><i>An experimental Python Twitter bot for cryptocurrency price lookups (2021).</i></b></p>

> [!NOTE]
> Historical project. The original Twitter and Nomics integrations are preserved for reference; current API compatibility has not been tested. This is not a live price service.

## How it worked

```mermaid
flowchart LR
  A["Mention with #BTC #ETH"] --> B["Extract hashtags"]
  B --> C["Match known symbols"]
  C --> D["Request Nomics price API"]
  D --> E["Format Twitter reply"]
```

The bot extracted ticker symbols from mentions, intersected them with the bundled cryptocurrency-symbol list, and requested prices only for recognized symbols. It stored the last processed mention ID to avoid duplicate replies.

## Offline demonstration

<p align="center"><img src="docs/assets/demo.png" width="760" alt="Actual offline cryptocurrency symbol loading test"></p>

*The actual `symbols.py` module and bundled dictionary were used in a small offline harness; no price service or Twitter API was contacted.*

```python
from symbols import symbols
example = ["BTC", "Pokemon", "ETH", "Nintendo"]
print([s for s in example if s.upper() in symbols])
```

## Example input

These are historical request formats rather than live requests:

```text
@PricesBot #BTC
@PricesBot #BTC #ETH #DOGE
@PricesBot #BTC #Pokemon #ETH #Nintendo
```

In the third example, the symbol filter retains BTC and ETH and ignores the unrelated hashtags. No current prices are shown.

## Source layout

| File | Responsibility |
| --- | --- |
| `bot.py` | Mention processing and replies |
| `crypto.py` | Historical cryptocurrency price API integration |
| `symbols.py` | Symbol handling |
| `cryptocurrencies.json` | Known cryptocurrency symbols |

The original script was invoked with `python bot.py`. Running it now requires reviewing the old API integrations and setting up authorized development credentials. Do not publish API credentials.

## Credits

[Tweepy](https://github.com/tweepy/tweepy), [cryptocurrency symbols](https://github.com/crypti/cryptocurrencies), [CSDojo's Twitter bot tutorial](https://www.youtube.com/watch?v=W0wWwglE1Vc).
