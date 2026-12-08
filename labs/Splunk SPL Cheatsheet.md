# Splunk SPL Cheatsheet

A quick refresher for when you haven't used Splunk in a while. Find the task in the lookup table below, then jump to that section for the syntax and an example. Examples use the indexes `windowslogs` and `vpnlogs`: swap in your own index and field names.

## Quick lookup: find the command you need

| I want to... | Use | Section |
| --- | --- | --- |
| Find events containing a keyword | Free-text search: `index=x keyword` | 2 |
| Limit the search to a time window | `earliest=` and `latest=` in the search | 12 |
| Filter by a field value | `field=value`, `!=`, `<`, `>` | 3 |
| Match part of a value or an IP subnet | Wildcard `*`, CIDR `/16` | 3 |
| Combine conditions | `AND`, `OR`, `NOT`, `IN`, parentheses | 3, 4 |
| Show only certain columns | `table` | 6 |
| Keep or remove fields | `fields` | 5 |
| Remove duplicate values | `dedup` | 5 |
| Rename a field | `rename` | 5 |
| Filter with a pattern (regular expression) | `regex` | 5 |
| Sort, flip the order, or take the first or last N | `sort`, `reverse`, `head`, `tail` | 6 |
| Count events, overall or per field | `stats count by` | 8 |
| See the most or least common values | `top`, `rare` | 8 |
| Chart activity over time | `timechart` | 8 |
| Create or change a field, or do a calculation | `eval` | 9 |
| Add country or city for an IP address | `iplocation` | 9 |
| Add info from a CSV file | `lookup` | 9 |
| Combine two data sources that share a field | `join` with a subsearch | 7 |
| Filter after a calculation | `where` | 10 |
| Spot unusual or rare behavior | `eventstats` + `where` | 10 |
| Turn a search into an alert | Save As, then Alert | 11 |

## 1. Splunk Search & Reporting App

| Part | What it does |
| --- | --- |
| Search Head | Where you type your queries |
| Time Picker | Choose the time range of the search |
| Search History | Saves queries you used before |
| Data Summary | Shows the hosts, sources and sourcetypes available |

**Index** = like a database or container that organizes the data. Example: `index=windowslogs`. Spaces around `=` are fine (`index = windowslogs` works too).

**Fields sidebar (left panel)**

- **Selected Fields**: the default extracted fields. You can click other fields to toggle them as Selected.
- **Interesting Fields**: other fields Splunk found. Click one to see its top values.
- **#** = numeric field, **α** = text (string) field.
- **Count** = number of events that contain that field.
- Click "More fields" to see and select any other available fields.

## 2. Search basics

**Free-text search** finds a keyword anywhere in the event (not case-sensitive). Good when you don't know the field names.

```
index=windowslogs alice
```

**Rules to remember**

- Everything **before the first pipe `|`** is the *base search*: it decides which events to fetch. Put your filters here (faster).
- Everything **after a pipe** is a *command* that works on those results.
- Field names are **case-sensitive** (`Image` is not `image`). Values are not.
- Filters only work on events that are parsed into fields.

## 3. Operators

### Relational (compare)

| Operator | Example | Meaning |
| --- | --- | --- |
| `=` | `UserName=Mark` | Field equals Mark |
| `!=` | `UserName!=Mark` | Field is not Mark |
| `<` | `Age<10` | Less than 10 |
| `<=` | `Age<=10` | Less than or equal to 10 |
| `>` | `Outbound_Traffic>50` | Greater than 50 |
| `>=` | `Outbound_Traffic>=50` | Greater than or equal to 50 |

```
index=windowslogs AccountName!=SYSTEM
```

### Logical (combine)

| Operator | Example | Meaning |
| --- | --- | --- |
| `NOT` | `NOT UserName=*` | Events where the field does **not exist** (not the same as `!=`) |
| `AND` | `UserName=David AND IPAddress=10.10.10.10` | Both must be true |
| `OR` | `UserName=David OR UserName=John` | Either can be true |
| `IN` | `UserName IN(David, John)` | Shorter version of OR, great for long lists |

`AND` is **implied**, so these two are the same:

```
index=windowslogs AccountName!=SYSTEM AND AccountName=James
index=windowslogs AccountName!=SYSTEM AccountName=James
```

### Wildcards and CIDR

| Example | Meaning |
| --- | --- |
| `status=*fail*` | Matches failed, failure, appfail, etc. |
| `DestinationIp=172.*` | Any IP starting with 172. |
| `DestinationIp=172.18.0.0/16` | Any IP inside that subnet (CIDR search) |
| `Image=*.exe` | Any value ending in .exe |

*Remember:* the wildcard is `*` in a normal search, but `%` inside `where like()`.

## 4. Order of evaluation

**Quotes** `""` treat text as one exact phrase.

- `failed login` finds events with *failed* and *login* in any order.
- `"failed login"` finds the exact phrase, word order matters.
- `"TO BE OR NOT TO BE"` quotes also stop `OR` / `NOT` from being treated as operators.

**Parentheses** group conditions. Splunk evaluates `OR` **before** `AND`, so always use parentheses when mixing them.

| You want | Write it as |
| --- | --- |
| alice AND bob, or charlie alone | `(alice AND bob) OR charlie` |
| alice AND (bob OR charlie) | `alice AND (bob OR charlie)` |

Without parentheses, `alice AND bob OR charlie` is evaluated as `alice AND (bob OR charlie)`, which is a common mistake.

## 5. Filtering commands

| Command | What it does | Example |
| --- | --- | --- |
| `fields` | Keep (or remove with `-`) specific fields | `index=windowslogs \| fields host User SourceIp` |
| `dedup` | Remove duplicate values (one event per unique value) | `... \| dedup SourceIp` |
| `rename` | Change a field name | `... \| rename User as Employee` |
| `regex` | Filter using a regular expression (PCRE) | `index=windowslogs \| regex Image="\.exe$"` |

**Notes**

- `fields -FieldName` removes a field. The `+` is optional.
- `dedup` is handy for cleaning noisy logs (Microsoft 365 can send 50 events for one action) and for subsearches.
- `rename` also shortens JSON/XML field names. `rename request.* as *` turns `request.path` into `path` and `request.ip` into `ip`.
- In `regex`, `\.` means a literal dot and `$` means "end of the value".

## 6. Structuring commands

| Command | What it does | Example |
| --- | --- | --- |
| `table` | Show only the fields you choose, as a clean table | `index=windowslogs \| table _time EventID Hostname SourceName` |
| `head` | First (newest) N events. Speeds up searches | `... \| head 20` |
| `tail` | Last N events (default 10) | `... \| tail 20` |
| `sort` | Sort by a field (use `-` for descending) | `... \| sort User` |
| `reverse` | Flip the order of the results | `... \| reverse` |

**Timeline recipe** (see what happened on one host, oldest first):

```
index=windowslogs Hostname=Salena.Adam
| table _time Hostname EventID Category
| reverse
```

## 7. Subsearches and join

Use when you need to combine **two data sources** that share a field. Example: Sysmon Event 1 (process created) has `LogonId` but not `LogonType`. Security Event 4624 (logon) has `LogonType`. Join them using the shared ID:

```
index=windowslogs EventID=1
| join LogonId
    [ search index=windowslogs EventID=4624
    | rename TargetLogonId as LogonId
    | fields LogonId LogonType IpAddress]
| table _time Image User LogonType IpAddress
```

**How it works**

1. The subsearch inside `[ ... ]` runs first and starts with the `search` command.
2. It renames `TargetLogonId` to `LogonId` so the field names match.
3. It returns `LogonId`, `LogonType`, `IpAddress`.
4. The main search finds Sysmon Event 1 events and adds the matching `LogonType` and `IpAddress`.

**Warning:** subsearches are powerful but slow on big data. Often `stats` + `eval` is faster. Use subsearch + join when you need to enrich data source A with fields from data source B.

## 8. Transforming commands (summaries and stats)

These turn raw events into counts, tables and charts.

| Command | What it does | Example |
| --- | --- | --- |
| `top` | Most frequent values (default 10) | `... \| top User limit=5` |
| `rare` | Least frequent values (default 10) | `... \| rare User limit=5` |
| `highlight` | Marks terms in the Raw view | `... \| highlight User EventID Image "Process accessed"` |
| `stats` | Calculate counts, sums, averages, etc. | `... \| stats count by EventID \| sort EventID` |
| `chart` | Results as a table ready for charts | `... \| chart count by User` |
| `timechart` | Change over time | `... \| timechart span=30m count by Image limit=5` |

**`stats` functions**

| Function | Example | Gives you |
| --- | --- | --- |
| count | `stats count by SourceIp` | Number of events |
| avg | `stats avg(ProcessCount)` | Average |
| max | `stats max(Price)` | Highest value |
| min | `stats min(UserAge)` | Lowest value |
| sum | `stats sum(Cost)` | Total |

**Tips**

- For `highlight`, switch the results view from **List** to **Raw** to see it.
- `timechart` example removes empty values first: `index=windowslogs Image!="" | timechart span=30m count by Image limit=5`.

## 9. Enrichment and field manipulation

**`iplocation`** adds geographic info (City, Region, Country) to IP addresses.

```
index=windowslogs | iplocation SourceIp | stats count by Country
```

**`lookup`** enriches events using a CSV/lookup table. Here the lookup `user_roles` matches `Hostname` and adds `UserRole`:

```
index=windowslogs
| lookup user_roles Hostname OUTPUT UserRole
| stats count by Hostname UserRole
```

**`eval`** creates or changes fields and does calculations. Example: give readable names to numeric logon types.

```
index=windowslogs
| eval LogonTypeDesc = case(LogonType == 3, "Network Logon", LogonType == 5, "Service")
| stats count by LogonType LogonTypeDesc
```

## 10. Anomaly detection (finding outliers)

Use `index=vpnlogs` and **All time**.

**New commands**

- `eventstats`: like `stats`, but **keeps the original events** so you can keep working with them.
- `where`: like `search`, but more powerful (supports math and functions).

### Outliers by country (rare user + country pairs)

```
index=vpnlogs
| eventstats count as logins_by_user by user
| eventstats count as logins_by_user_country by user src_country
| eval country_freq=logins_by_user_country/logins_by_user
| where country_freq < 0.1
| table _time user src_ip src_country country_freq
```

| Line | What it does |
| --- | --- |
| 2 | Counts total logins per user |
| 3 | Counts logins per user **and** country |
| 4 | Works out how often the user logs in from that country (a fraction) |
| 5 | Keeps only rare pairs. `0.1` is the **threshold** (sensitivity) |
| 6 | Shows the outliers as a table |

Example: user kbrown had 200 logins and only 1 from Austria, so frequency is 0.005. That is a strong signal of either VPN use or a breach.

### Outliers by login hour

**Key terms**

- `typical_hour`: the average hour a user logs in.
- `stdev_hour`: how predictable they are (0 = very predictable).
- `zscore`: how many standard deviations a login is away from their typical hour. `zscore=3` means very unusual for that user.

```
index=vpnlogs
| eval hour=tonumber(strftime(_time, "%H")) + tonumber(strftime(_time, "%M"))/60
| eventstats avg(hour) as typical_hour stdev(hour) as stdev_hour by user
| eval zscore=abs(hour - typical_hour) / stdev_hour
| where zscore > 3
| eval hour=round(hour, 2), typical_hour=round(typical_hour, 2)
| eval stdev_hour=round(stdev_hour, 2), zscore=round(zscore, 2)
| table _time user src_ip src_country hour typical_hour stdev_hour zscore
| sort - zscore
```

Example: jsmith normally logs in around 13:30 with low deviation, but one login was at 18:30, which is worth investigating.

*Tip:* `sort - zscore` puts the most unusual logins first.

### Going further

Impossible Travel and similar detections use the same building blocks, plus IP geolocation (`iplocation`), threat intel (`lookup`) and Splunk's machine learning commands `fit` and `apply`.

## 11. Alerts

**Alert = saved SPL search + schedule + trigger condition + action.**

**To create one**

1. Run the search and check it returns what you expect.
2. Click **Save As**, then **Alert**.
3. Set the schedule (for example, every 15 minutes).
4. Set the trigger condition (for example, number of results is greater than 0).
5. Choose the action (email, add to Triggered Alerts, webhook).

## 12. Quick reference: gotchas

- Before the first pipe is the base search (filters). After a pipe is a command.
- Field names are case-sensitive, values are not.
- `!=` vs `NOT field=*`: `!=` needs the field to exist, `NOT field=*` finds events without the field.
- `*` in search, `%` in `where like()`.
- Use parentheses whenever you mix `AND` and `OR`.
- `earliest` is inclusive and `latest` is exclusive when setting a time window in the search.
- Set the time picker to **All time** when working with older sample data.
- Filter early (base search) for speed; use `stats` + `eval` instead of `join` on large data.

## 13. Mini workflow for an investigation

1. Start broad: `index=windowslogs`
2. Narrow with filters: add `Hostname=...`, `EventID=...`, `User=...`
3. Trim noise: `| fields ...` or `| dedup ...`
4. Show what matters: `| table _time ...`
5. Order it: `| sort _time` or `| reverse` for a timeline
6. Summarize: `| stats count by ...`, `| top ...`, `| rare ...`
7. Enrich: `| iplocation`, `| lookup`, `| eval`
