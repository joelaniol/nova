# Proxy Routing & Network Interception

Proxy profile management, authentication, traffic redirection, and CDP network request/response interception.

* **Core Architecture Guide:** [Core Features: Network](../../../core-features/network/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

<!-- generated:tool-list (from the tool pages in this folder; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
## Tool Inventory (30 Tools)

Capability bundles of these tools: `connector_ops`, `page_read_debug`, `proxy_management`.

| Tool | What it does |
| :--- | :--- |
| **[`nova.net_devices`](nova-net-devices.md)** | Reads Nova's network inventory: every device `nova.net_scan` has found, with what it is, its addresses and open ports, and whether it was seen lately. Also compares two stored scans. |
| **[`nova.net_devices_update`](nova-net-devices-update.md)** | Gives a device of the network inventory a name and a note, or forgets it. |
| **[`nova.net_dns`](nova-net-dns.md)** | Looks up DNS records like `dig` or `nslookup`, compares several resolvers, and says what the answers mean. |
| **[`nova.net_monitor_delete`](nova-net-monitor-delete.md)** | Deletes a network monitor with everything it measured. |
| **[`nova.net_monitor_list`](nova-net-monitor-list.md)** | Lists the network monitors with their state, open events, the last 15 minutes, disk size and the free probe budget. |
| **[`nova.net_monitor_report`](nova-net-monitor-report.md)** | What a network monitor measured over a window: probe success, reachability and coverage kept apart, percentiles, RTT variation, gaps with their reason, outages and other events with their probable location and, with a route, every hop. |
| **[`nova.net_monitor_start`](nova-net-monitor-start.md)** | Starts a long-term connection monitor (like PingPlotter or Smokeping) that keeps measuring while Nova runs, or resumes a paused one. |
| **[`nova.net_monitor_stop`](nova-net-monitor-stop.md)** | Pauses a network monitor; its measurements stay. |
| **[`nova.net_ping`](nova-net-ping.md)** | Ping, traceroute in rounds (like mtr or PingPlotter), TCP ping and a Path-MTU check from this PC, with findings that say what the numbers mean. |
| **[`nova.net_probe`](nova-net-probe.md)** | Checks from this PC which TCP ports of a host are reachable, and whether an HTTP proxy there opens a CONNECT tunnel. |
| **[`nova.net_scan`](nova-net-scan.md)** | Scans a network from this PC: finds the devices in a range, checks which TCP ports answer, and names what each device probably is, with the evidence behind it. |
| **[`nova.net_scan_status`](nova-net-scan-status.md)** | Shows the progress or the result of a `nova.net_scan` job, or lists the scans of this Nova session and the latest stored scans. |
| **[`nova.net_scan_stop`](nova-net-scan-stop.md)** | Stops a running `nova.net_scan` and returns what it found so far. |
| **[`nova.network_intercept_add`](nova-network-intercept-add.md)** | Deposits a CDP network interception rule to mock responses, inject delays, modify headers, or fail requests. |
| **[`nova.network_intercept_clear`](nova-network-intercept-clear.md)** | Disarms network interception rules: by rule ID, by tab ID, or globally across the entire browser. |
| **[`nova.network_intercept_list`](nova-network-intercept-list.md)** | Lists currently armed network interception rules with remaining hit budgets and expiration timers. |
| **[`nova.network_replay`](nova-network-replay.md)** | Targeted HTTP request repeater for replaying, editing, and comparing network payloads out-of-band. |
| **[`nova.proxy_create`](nova-proxy-create.md)** | Creates a new proxy profile with host, port, protocol, and optional credentials. |
| **[`nova.proxy_disconnect`](nova-proxy-disconnect.md)** | Manually disconnects the proxy for a target scope, blocking all HTTP(S) traffic as an emergency kill switch. |
| **[`nova.proxy_list`](nova-proxy-list.md)** | Lists all configured proxy profiles with connection settings, protocols, and sandbox bindings. |
| **[`nova.proxy_log`](nova-proxy-log.md)** | Reads recent redacted proxy routing and diagnostic log entries from disk. |
| **[`nova.proxy_reconnect`](nova-proxy-reconnect.md)** | Reconnects a disconnected proxy and verifies connectivity before unblocking network traffic. |
| **[`nova.proxy_remove`](nova-proxy-remove.md)** | Deletes a proxy profile and resets any sandbox bindings back to the global default. |
| **[`nova.proxy_set_password`](nova-proxy-set-password.md)** | Stores or clears encrypted proxy authentication credentials using Windows DPAPI. |
| **[`nova.proxy_status`](nova-proxy-status.md)** | Queries real-time connectivity status, latency, and external IP for a proxy profile. |
| **[`nova.proxy_switch`](nova-proxy-switch.md)** | Dynamically switches the active proxy for global tabs or a specific sandbox without restarting Nova. |
| **[`nova.proxy_test`](nova-proxy-test.md)** | Executes an active network diagnostic probe through a proxy profile to verify connectivity and external IP. |
| **[`nova.proxy_update`](nova-proxy-update.md)** | Updates host, port, protocol, or bypass list of an existing proxy profile. |
| **[`nova.tab_protect`](nova-tab-protect.md)** | Write protection for one tab: click through a live page without changing anything. |
| **[`nova.tls_inspect`](nova-tls-inspect.md)** | Inspects the TLS certificate and server configuration of one host in depth: full chain, names, purpose, validation level, protocol and cipher support, HSTS and Certificate Transparency subdomains. |
<!-- /generated:tool-list -->

---

## Related Documentation

* [MCP Protocol & Transport Specifications](../../protocol-and-transport.md)
* [Agent Integration Hub](../../../integration/README.md)
* [Core Features Hub](../../../core-features/README.md)
