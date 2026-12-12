# Judaica Finder: Judaica and Jewish gift search for AI assistants (remote MCP server)

Search Judaica and Jewish gifts on AliExpress from Claude, ChatGPT, Cursor, VS Code, Cline or any MCP client, with prices in the shopper's currency and labels for what a listing cannot prove, and read Judaica Finder's buying guides: mezuzah case vs kosher mezuzah, Hanukkah dates 2026-2028, Hebrew name necklace spelling, kippah sizes, bar mitzvah and wedding gifts, Shabbat and Passover items, the Jewish holidays 2027-2028. And get the Hebrew blessings for Shabbat and the holidays, with transliteration and English.

- **Endpoint:** `https://judaicafinder.com/mcp` (Streamable HTTP)
- **No install, no account, no API key:** a hosted, read-only server
- **Official MCP Registry:** `com.judaicafinder/search`
- **Docs:** https://judaicafinder.com/mcp · **Website:** https://judaicafinder.com · **Guides:** https://judaicafinder.com/guides/

## Why it exists

Searching "mezuzah" or "menorah" on a marketplace returns casting molds, other faiths' items and listings that promise a "kosher scroll" that is only a print. Judaica Finder understands Judaica words and spellings (chanukah, hanukkiah, yarmulke, magen david, Hebrew words such as מזוזה), removes listings that are not Judaica, and labels each listing honestly:

- a mezuzah listing is the **case only**; a printed scroll is not a kosher mezuzah
- gold usually means **gold colour or plating** unless the seller says solid
- "925" and "made in Israel" are **the seller's claims**
- **sets and minimum orders** are marked (kippahs often come in 50s)
- a **seven-branch menorah** is not a Hanukkah menorah
- tefillin and tzitzit: **cannot be verified as kosher**; buy them from a scribe or Judaica shop

## Connect

```json
{
  "mcpServers": {
    "judaicafinder": {
      "type": "http",
      "url": "https://judaicafinder.com/mcp"
    }
  }
}
```

| Client | How |
|---|---|
| Claude (web / desktop) | Settings → Connectors → Add custom connector → URL `https://judaicafinder.com/mcp` |
| Claude Code | `claude mcp add --transport http judaicafinder https://judaicafinder.com/mcp` |
| Cursor | Install this plugin, or add the JSON above to `~/.cursor/mcp.json` |
| VS Code | Command Palette → *MCP: Add Server* → HTTP → `https://judaicafinder.com/mcp` |
| Cline / Kilo / Windsurf | Add a remote server with type `streamableHttp` and the URL above |
| Clients without HTTP support | `npx -y mcp-remote https://judaicafinder.com/mcp` |

See [llms-install.md](llms-install.md) for step-by-step instructions an AI agent can follow.

## Tools

All four tools are read-only.

### `search_judaica`

| Parameter | Type | Notes |
|---|---|---|
| `query` | string, **required** | e.g. "silver mezuzah case for outdoor door", "bar mitzvah gift", "hebrew name necklace", "kippah" |
| `country` | string | ISO 3166-1 alpha-2 delivery country (`US`, `GB`, `CA`, `AU`, `IL`, `FR`…). Default `US` |
| `max_results` | integer | 1-20, default 8 |
| `max_usd` | number | Budget ceiling in US dollars |

Returns listings with price in the delivery country's currency, orders, feedback, image, link and labels, plus a link to all results on judaicafinder.com.

### `search_guides`
Searches the site's buying guides and category pages (mezuzah, Hanukkah dates, Star of David metals and chain length, chai meaning, the hamsa, Hebrew name spelling, kippahs, bar and bat mitzvah gifts, wedding gifts, Purim 2027, what Judaica to buy or not buy on AliExpress, the Jewish holidays 2027-2028, Shabbat and Passover items such as kiddush cups, candlesticks, challah boards, washing cups, havdalah sets and seder plates, holiday greetings, candle lighting blessings and holiday prayers). Most guides are also in French, Spanish and Hebrew.

### `get_guide`
Returns one page as Markdown, by a URL from `search_guides`.

### `get_blessing`

| Parameter | Type | Notes |
|---|---|---|
| `query` | string, **required** | The occasion or blessing, in English or Hebrew: "shabbat candles", "festival candles", "hanukkah", "kiddush", "challah", "havdalah", "four questions", "ברכה על נרות שבת" |
| `max_results` | integer | 1-10, default 3 |

Returns the blessing or short prayer in Hebrew with vowels, a transliteration and an English translation, with when it is said and the guide it comes from. Covers candle lighting for Shabbat, festivals, Yom Kippur and Hanukkah, Shehecheyanu, kiddush, hamotzi, washing the hands, fruit and the Rosh Hashanah apple, shofar, sukkah, lulav, the search for chametz, matzah, maror, the Omer, havdalah, the Shema, Lecha Dodi, Shalom Aleichem, Avinu Malkeinu and the Four Questions. The wording is the common Ashkenazi one with Sephardi and Chabad differences noted, checked against published siddurim; the divine name is written ה' and read Adonai.

## Prompts

- `jewish_gift`: gift ideas for an occasion and budget, each backed by a real listing
- `check_before_buying`: what to check for a mezuzah, Hebrew name necklace or menorah before ordering online

## Notes

- Prices come from AliExpress at the time of the search and change often.
- Listing links are affiliate links: Judaica Finder may earn a commission at no extra cost to the buyer. Results are not paid placements.
- For questions of Jewish law, ask a rabbi. Judaica Finder never claims a scroll, tefillin or tzitzit is kosher.
- Privacy: https://judaicafinder.com/privacy/ · Contact: shop@alifindme.com

Judaica Finder is a [OneFindMe](https://onefindme.com/) project.

## License

MIT
