# Splunk Setup and Data Ingestion Cheatsheet 

A quick refresher for installing Splunk, sending data into it, and checking that it arrived. Find your task in the lookup table, then jump to that section for the commands. Names like `my_index` and `<splunk-ip>` are placeholders—swap in your own.

---

## Quick Lookup: Find What You Need

| I want to... | Use | Section |
| --- | --- | --- |
| Understand the parts of a Splunk setup | Forwarder, indexer, search head, deployment server | 1 |
| Install Splunk on Linux | `tar xvzf ... -C /opt`, then `./splunk start --accept-license` | 2 |
| Start, stop, restart, or check Splunk | `splunk start`, `stop`, `restart`, `status` | 3 |
| Make Splunk start on boot | `splunk enable boot-start` | 3 |
| Add a test event or search from the terminal | `splunk add oneshot`, `splunk search` | 3 |
| Know which port does what | `8000`, `8089`, `9997` | 4 |
| Make Splunk listen for forwarder data | **Settings > Forwarding and receiving > Receive data** | 5 |
| Create an index | **Settings > Indexes > New Index** | 5 |
| Install the universal forwarder | `tar xvzf splunkforwarder.tgz -C /opt` | 6 |
| Fix the port `8089` conflict | Change the forwarder management port to `8090` | 6 |
| Point the forwarder at Splunk | `splunk add forward-server <ip>:9997` | 7 |
| Send a log file to an index | `splunk add monitor <file> -index <name>` | 7 |
| Check what the forwarder is monitoring | `inputs.conf` | 7 |
| Test that data really arrives | `logger "message"`, then search for it | 7 |
| Find Linux log files | `/var/log` | 8 |
| Forward Windows logs | Windows forwarder + `splunk.exe add monitor` | 9 |
| Manage many forwarders remotely | Deployment server | 9 |
| Add a log file using the web interface | **Settings > Add Data > Monitor** | 10 |
| Fix something that is not working | Gotchas | 11 |

---

## 1. How a Splunk Setup Fits Together

| Component | What It Does |
| --- | --- |
| **Forwarder** | A small agent installed on the machine that has the logs. It collects data and sends it to Splunk. |
| **Indexer** | Receives data, processes it, and stores it in an index so it becomes searchable. |
| **Search head** | What analysts use. You type searches here, and it shows results, dashboards, reports, and alerts. |
| **Deployment server** | Optional. A central manager that configures and updates many forwarders remotely so you do not log in to each machine. |

### Two Kinds of Forwarder

* **Universal forwarder:** Lightweight; sends raw data as it is.
* **Heavy forwarder:** Can parse or filter data before sending it.

### Good to Know

* **Lab vs. production:** In a small lab, one Splunk instance does both the indexer and search head jobs. In big environments, they run on separate hosts (for example, several indexers and one or more search heads).
* **Search-time vs. index-time parsing:** Splunk mostly uses search-time parsing—raw events are stored as they are, and fields are extracted when you search. This is flexible (you can reinterpret data without re-indexing) but uses more CPU on the search head. Elastic leans more on index-time parsing, which makes searches faster but puts more work on the indexing side.

---

## 2. Install Splunk Enterprise on Linux

1. Download the installer from the Splunk website (you need a Splunk account).
2. Switch to `root` and unpack it into `/opt`:
```bash
sudo su
tar xvzf splunk_installer.tgz -C /opt

```


3. Go to the `bin` folder and start Splunk, accepting the license:
```bash
cd /opt/splunk/bin
./splunk start --accept-license

```


4. On the first run, create an admin username and password (minimum 8 characters; nothing shows on screen while you type the password).
5. Open the web interface at `http://<hostname-or-ip>:8000` and log in with that account.

> **Note:** A lab can use `root`, but in real environments create a dedicated low-privilege user for Splunk. It only needs enough permission to read the log files and run Splunk, not admin rights.

---

## 3. Everyday CLI Commands

Run these from `/opt/splunk/bin` (use `./splunk ...`):

| Command | What It Does |
| --- | --- |
| `splunk start` | Starts Splunk. Has no effect if it is already running. |
| `splunk stop` | Stops Splunk. |
| `splunk restart` | Restarts Splunk. Use it after configuration changes. |
| `splunk status` | Shows whether Splunk is running (and any errors). |
| `splunk enable boot-start` | Starts Splunk automatically when the machine boots. |
| `splunk add oneshot <file> -index <name>` | Loads a single file into an index once. Good for testing. |
| `splunk search <keyword>` | Runs a search from the terminal. |
| `splunk help` | Lists all CLI commands. Use `splunk help <command>` for details on one. |

On startup, Splunk checks that its ports are open (`8000`, `8089`, `8065`, and `8191`) and shows the web address.

---

## 4. Ports to Know

| Port | Used For |
| --- | --- |
| **8000** | Splunk Web (the interface you open in the browser) |
| **8089** | Management traffic (`splunkd`). Splunk Enterprise and the forwarder both use it by default |
| **9997** | Default port where Splunk receives data from forwarders |
| **8090** | Port to switch the forwarder's management to when both run on one machine |
| **8065 & 8191** | Internal ports (app server and KV store) that Splunk checks at startup |

---

## 5. Splunk Side: Receive Data and Create an Index

### Turn On Receiving

1. Go to **Settings > Forwarding and receiving**.
2. Next to **Receive data**, click **+ Add new**.
3. Enter the port (the default is `9997`) and **Save**.
4. You can return later to disable or delete it.

### Create an Index

1. Go to **Settings > Indexes** and click **New Index**.
2. Enter an index name (for example, `linux_host`) and keep the default settings.
3. Click **Save**.

The **Indexes** page also shows each index's size, event count, and path. Splunk includes internal indexes that track its own performance. If you do not name an index when sending data, Splunk puts it in the default index called `main`.

---

## 6. Install and Start the Universal Forwarder

1. Download the forwarder for your operating system.
2. As `root`, unpack it into `/opt`:
```bash
tar xvzf splunkforwarder.tgz -C /opt

```


3. Start it and create its own admin login:
```bash
cd /opt/splunkforwarder/bin
./splunk start --accept-license

```



**Port conflict (only when the forwarder and Splunk run on the same machine):** Both want management port `8089`. Splunk reports that the port is already bound and asks `Would you like to change ports? [y/n]`. Answer `y` and enter a new management port such as `8090`. In real setups the forwarder runs on a separate machine, so this usually does not happen.

---

## 7. Forwarder Side: Send Data and Test It

Run these from `/opt/splunkforwarder/bin`:

### Step 1: Tell the Forwarder Where to Send Data

```bash
./splunk add forward-server <splunk-ip>:9997

```

It prompts for the forwarder's admin username and password. Success output: `Added forwarding to: <splunk-ip>:9997`.

### Step 2: Choose a File to Monitor and Which Index It Goes To

```bash
./splunk add monitor /var/log/syslog -index linux_host

```

### Step 3: Check the Configuration in `inputs.conf`

```bash
cat /opt/splunkforwarder/etc/apps/search/local/inputs.conf

```

You should see something like:

```ini
[monitor:///var/log/syslog]
disabled = false
index = linux_host

```

`inputs.conf` defines what data Splunk collects. You can also edit it directly to add or change inputs.

### Step 4: Send a Test Log with `logger`

`logger` is a built-in Linux tool that writes a message to `syslog`:

```bash
logger "my-unique-test-message"
tail -1 /var/log/syslog

```

In Splunk's **Search & Reporting** app, search for it:

```spl
index=linux_host "my-unique-test-message"

```

If the event appears, the full pipeline works: file, forwarder, network, indexer, and search.

---

## 8. Linux Log Locations

Important Linux logs live in `/var/log`. Run `ls /var/log` to list them. Common paths:

| File or Folder | Contains |
| --- | --- |
| `syslog` | General system messages |
| `auth.log` | Logins, `sudo`, and authentication |
| `kern.log` | Kernel messages |
| `dpkg.log` and `apt/` | Package installs and updates |
| `apache2/` | Apache web server logs (such as `access.log`) |
| `btmp`, `wtmp`, `lastlog` | Login records (failed, successful, last login) |

Ingest any of them the same way as `syslog` using `add monitor`.

---

## 9. Forwarding Windows Logs and Using a Deployment Server

### Windows Forwarder

1. Install the universal forwarder on the Windows machine and enter the Splunk server's IP address as the receiving indexer during setup.
2. Add a monitor using PowerShell:
```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk.exe add monitor C:\Windows\System32\winevt\Logs\Security.evtx

```


3. Windows Security logs then appear in **Search & Reporting**.

### Deployment Server (Manage Many Forwarders Remotely)

Enable and restart on the deployment server host:

```bash
./splunk enable deploy-server
./splunk restart

```

Then in the web interface:

1. Go to **Settings > Data inputs > Forwarded inputs** and click **+ Add new** next to **Windows Event Logs**.
2. The Windows machine appears under **Available hosts**. Select it and assign a **server class** name (a group of Splunk instances—such as forwarders—that receive the same configuration).
3. Choose the log types to forward (for example, `Application`, `Security`, `Setup`, and `System`).
4. Create a new index (for example, `windows`), review, and submit.
5. Check the new index in **Search & Reporting**.

---

## 10. Add a Log File Using the Web Interface

Example: ingest an Apache access log.

1. Go to **Settings > Add Data**.
2. Choose **Monitor**, then **Files & Directories**.
3. Enter the file path (for example, `/var/log/apache2/access.log`). Choose **Continuously monitor** to ingest new logs as they arrive, or index the file once.
4. Select **Source Type**: choose **Web**, then `access_combined`.
5. Set the `host` field value (a friendly name for the machine) and create a new index (for example, `web`).
6. Review, **Submit**, then search.

If no logs appear right away, generate activity (for example, browse the website) and search again:

```spl
index=web

```

> **Tip:** The CLI way (`add monitor`) and the web way (**Add Data**) accomplish the same thing. Use whichever you prefer.

---

## 11. Gotchas and Troubleshooting

* **No data in Splunk?** Check in this order:
1. Is receiving enabled on Splunk (port `9997`)?
2. Does the forwarder point to the right IP and port?
3. Does the named index already exist?
4. Are you searching the right index and time range (try **All time**)?


* **Index does not exist yet:** Create the index in Splunk before sending data to it, or events will not land where expected.
* **Forgot to name an index:** Data went to `main`.
* **Port `8089` already bound:** Both Splunk and the forwarder are running on the same machine. Change the forwarder's management port (for example, to `8090`).
* **Configuration changes not taking effect:** Run `splunk restart`.
* **Username/password prompt during `add forward-server` or `add monitor`:** Enter the forwarder's own admin login, not necessarily the Splunk Web login.
* **Forwarder cannot read a file:** The user running the forwarder needs read permission on that log file.
* **Use a unique test message with `logger`:** Makes events easy to spot in search results.
* **Avoid running Splunk as `root` outside a lab.**
* **`oneshot` vs. `monitor`:** `oneshot` loads a file once; `monitor` keeps watching the file for new lines.

---

## 12. Mini Workflow: Get a New Data Source into Splunk

1. **Splunk:** Enable receiving (port `9997`) and create the index.
2. **Host:** Install the universal forwarder and start it.
3. **Host:** Run `splunk add forward-server <splunk-ip>:9997`.
4. **Host:** Run `splunk add monitor <log-file> -index <index-name>`.
5. **Host:** Verify `inputs.conf`.
6. **Test:** Write a unique test message (for example, with `logger`).
7. **Splunk:** Search `index=<index-name> "your test message"`.
8. **Scale:** Once verified, ingest real logs the same way.
