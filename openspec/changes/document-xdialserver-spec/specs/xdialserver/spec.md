# Spec Delta

## Purpose

Describes the behavior of the XDial server, the DIAL 2.2.1 server embedded by the XCast Thunder plugin: its service API for the plugin, the HTTP REST interface and SSDP discovery exposed to cast clients, and the platform behavior for app state and system actions. Reflects the current code, not intended behavior.

## ADDED Requirements

### Requirement: Service startup and network binding
The service SHALL start from a list of command-line style options and listen for DIAL REST on TCP port 56889 and for the device description on TCP port 56890, both bound to the IPv4 address of the configured network interface. A loopback-only REST listener SHALL also listen on port 56889. The interface defaults to `lo` when none is given.

#### Scenario: Interface has an address
- **WHEN** the service is started and the configured interface has an IPv4 address
- **THEN** the REST and device description servers listen on that address and the service instance is returned to the caller

#### Scenario: Interface has no address
- **WHEN** the configured interface has no IPv4 address on three consecutive attempts spaced 2 seconds apart
- **THEN** startup fails and no service instance is returned

#### Scenario: Port cannot be bound
- **WHEN** any of the three listeners cannot be opened
- **THEN** startup fails and no service instance is returned

### Requirement: Supported startup options
The service SHALL accept options for friendly name, manufacturer, model name, UUID, wake, interface name, and application list, plus the flags `--feature-friendlyname` and `--feature-wolwake`. Unset friendly name, manufacturer, model name, and UUID SHALL default to `DialClient`, `OEM`, `Device`, and `12345678-abcd-abcd-1234-123456789abc`.

#### Scenario: Defaults applied
- **WHEN** the service is started without friendly name, manufacturer, or model options
- **THEN** the device description reports `DialClient`, `OEM`, and `Device`

### Requirement: Server identifier persistence
The service SHALL use a server identifier in all REST and device description URLs. The identifier SHALL be taken from the `XDIAL_STATIC_APPS_LOCATION` environment variable when it is set and non-empty. Otherwise it SHALL be read from `/opt/.dial_uuid.txt`, or generated randomly and written to that file when the file is absent.

#### Scenario: First start without static identifier
- **WHEN** the service starts, `XDIAL_STATIC_APPS_LOCATION` is unset, and `/opt/.dial_uuid.txt` does not exist
- **THEN** a random identifier is generated and persisted to that file

#### Scenario: Later start
- **WHEN** the service starts and `/opt/.dial_uuid.txt` exists
- **THEN** the identifier stored in the file is reused

### Requirement: Initial disabled state and activation
The service SHALL start undiscoverable and not serving app requests. When the plugin reports activation as `true`, the service SHALL advertise via SSDP and serve app requests on the REST server. For any other activation value it SHALL stop advertising and stop serving app requests.

#### Scenario: Activation enabled
- **WHEN** the plugin reports activation `true` with a friendly name
- **THEN** the device is advertised via SSDP and the apps URI under the server identifier is served

#### Scenario: Activation disabled
- **WHEN** the plugin reports activation `false`
- **THEN** SSDP advertising is withdrawn and requests to the apps URI are no longer handled

#### Scenario: Before any activation
- **WHEN** the service has started and no activation has been reported
- **THEN** the device is not advertised via SSDP

### Requirement: Service shutdown
On shutdown the service SHALL stop advertising and serving requests, wait briefly for in-flight requests, stop its worker threads, close all listeners, and release the platform layer.

#### Scenario: Shutdown while enabled
- **WHEN** the service instance is destroyed while activation is enabled
- **THEN** SSDP advertising is withdrawn and all listeners are closed

### Requirement: Plugin-to-service updates are asynchronous
Calls from the plugin to report application state, activation, friendly name, application registrations, network standby mode, manufacturer name, and model name SHALL be queued and processed on a service worker thread, and the call SHALL return success without waiting for processing.

#### Scenario: Queued update
- **WHEN** the plugin reports an application state change
- **THEN** the call returns success immediately and the cache is updated later on the worker thread

### Requirement: Service-to-plugin notifications are asynchronous
Events from DIAL clients SHALL be delivered to the plugin through a notifier interface on a separate worker thread, in the order received. The events are: launch with parameters, launch, stop, hide, resume, and state request, each carrying the application name and, where applicable, an application instance identifier or launch parameters. Power-state changes SHALL be reported to the notifier directly.

#### Scenario: Launch request from client
- **WHEN** a DIAL client launches an app
- **THEN** the notifier receives a launch-with-parameters event carrying the app name, payload, query string, and additional data URL

### Requirement: Protocol version
The service SHALL report DIAL protocol version `2.2.1` to the plugin and in app state responses.

#### Scenario: Version query
- **WHEN** the plugin asks for the protocol version
- **THEN** `2.2.1` is returned

### Requirement: Application registration
The plugin SHALL register applications as a list of entries with name, prefixes, CORS origin suffix, and allow-stop flag. A registration SHALL replace all earlier registrations, stopping any running instance of an earlier app first. At most 64 entries SHALL be accepted, extra entries being ignored. Only registered apps SHALL be served.

#### Scenario: Registration replaces earlier list
- **WHEN** the plugin registers a new list while apps from an earlier list exist
- **THEN** the earlier apps are stopped and removed and only the new apps are served

#### Scenario: Too many entries
- **WHEN** the plugin registers more than 64 entries
- **THEN** only the first 64 are registered

### Requirement: Application name matching
An incoming app name SHALL match a registered app when it starts with one of the app's prefixes or equals the registered name exactly. A registration whose name matches an existing registration SHALL be rejected.

#### Scenario: Prefix match
- **WHEN** an app is registered with prefix `com.spotify` and a client requests `com.spotify.Other`
- **THEN** the request is served as that registered app

### Requirement: Command-line application list
When an application list option is given at startup, the service SHALL register the matching built-in apps among Netflix, YouTube, YouTubeTV, YouTubeKids, AmazonInstantVideo, `com.spotify.Spotify.TV`, Pairing, and system. Matching SHALL be case-insensitive substring matching. The system app SHALL be registered again after each plugin registration when the option contains `system`, and no apps SHALL be registered when the option is absent.

#### Scenario: Option lists netflix
- **WHEN** the application list option contains `netflix`
- **THEN** Netflix is registered with origin suffix `.netflix.com`

#### Scenario: No option
- **WHEN** no application list option is given
- **THEN** no built-in apps are registered and the system app is not registered after plugin registration

### Requirement: Cached application state
The service SHALL cache the latest state reported by the plugin per application and use it to answer client state queries. Cached state `running` SHALL be reported as running, `suspended` or `hidden` as hidden, and anything else, including no entry, as stopped.

#### Scenario: Plugin reports running
- **WHEN** the plugin reports state `running` for an app and a client then queries it
- **THEN** the client sees state `running`

#### Scenario: No cached state
- **WHEN** a client queries an app the plugin has never reported
- **THEN** the client sees state `stopped`

### Requirement: State refresh on query
Each client state query for a non-system app SHALL trigger a state request event to the plugin, so the cache is refreshed for later queries. The response to the current query SHALL use the cache as it was when the query arrived.

#### Scenario: State query
- **WHEN** a client queries the state of an app
- **THEN** the plugin receives a state request event for that app

### Requirement: Netflix state confirmation
When `ENABLE_NETFLIX_STOP` is `true`, the Netflix state SHALL be confirmed against the Thunder Netflix plugin: `deactivated` is reported as stopped, `suspended` as hidden, and any other state as running.

#### Scenario: Plugin deactivated
- **WHEN** `ENABLE_NETFLIX_STOP` is `true` and the Netflix Thunder plugin is `deactivated`
- **THEN** the client sees Netflix state `stopped` regardless of cached state

### Requirement: Netflix forced shutdown
When the file `/opt/enableXdialNetflixStop` exists and a client stops Netflix, the service SHALL deactivate the Netflix Thunder plugin before notifying the plugin of the stop request.

#### Scenario: Stop with flag file
- **WHEN** the flag file exists and a client sends a stop request for Netflix
- **THEN** the Netflix Thunder plugin is deactivated and a stop event is sent to the notifier

### Requirement: Friendly name update
The plugin SHALL be able to change the friendly name at runtime. The name SHALL appear in the device description only when `--feature-friendlyname` was given and the name is non-empty. Otherwise the startup friendly name SHALL be used.

#### Scenario: Feature enabled
- **WHEN** `--feature-friendlyname` is set and the plugin sets the friendly name to `LivingRoom`
- **THEN** later device description responses contain `LivingRoom`

#### Scenario: Feature disabled
- **WHEN** `--feature-friendlyname` is not set and the plugin sets a friendly name
- **THEN** the device description keeps the startup friendly name

### Requirement: Manufacturer and model update
The plugin SHALL be able to set the manufacturer and model names at runtime, and the values SHALL override the startup options in later device description responses.

#### Scenario: Model override
- **WHEN** the plugin sets model name `X1`
- **THEN** later device description responses contain `X1` as model name

### Requirement: SSDP advertisement
When enabled, the service SHALL advertise search target `urn:dial-multiscreen-org:service:dial:1` with USN `uuid:<device UUID>::urn:dial-multiscreen-org:service:dial:1` and LOCATION `http://<interface address>:56890/<server identifier>/dd.xml`, and SHALL include `BOOTID.UPNP.ORG: 1`.

#### Scenario: M-SEARCH
- **WHEN** a DIAL client searches for the DIAL search target while the service is enabled
- **THEN** the response carries the USN, LOCATION, and BOOTID headers

### Requirement: Wake-on-LAN header
The service SHALL include the header `WAKEUP: MAC=<interface MAC>;Timeout=10` in SSDP messages when `--feature-wolwake` is set at startup or while the plugin reports network standby mode as on. It SHALL remove the header when standby mode is reported off.

#### Scenario: Standby entered
- **WHEN** the plugin reports network standby mode on
- **THEN** SSDP messages include the WAKEUP header with the interface MAC and timeout 10

#### Scenario: Standby exited
- **WHEN** the plugin reports network standby mode off
- **THEN** the WAKEUP header is removed

### Requirement: Device description document
A GET for `/<server identifier>/dd.xml` on the device description port SHALL return status 200 with content type `text/xml; charset=utf-8`, an `Application-URL` header of `http://<interface address>:56889/<server identifier>/`, and a UPnP device document containing friendly name, manufacturer, model name, and `uuid:<UDN>`. Any other method SHALL return 400.

#### Scenario: GET dd.xml
- **WHEN** a client sends GET to the dd.xml URL
- **THEN** the response is 200 with the Application-URL header and the device XML

#### Scenario: Non-GET method
- **WHEN** a client sends POST to the dd.xml URL
- **THEN** the response is 400

### Requirement: Request validation on apps URI
The REST server SHALL serve apps at `/<server identifier>/<app name>[/<instance>[/hide]]`. It SHALL answer 501 when the client is not IPv4, the path shape is invalid, or the method is unsupported for the path, and 500 when the path is longer than 1023 characters. It SHALL answer 403 when no `Host` header is present, and 404 when the app is not registered.

#### Scenario: Unregistered app
- **WHEN** a client requests an app name that is not registered
- **THEN** the response is 404

#### Scenario: Missing Host header
- **WHEN** a client request has no Host header
- **THEN** the response is 403

#### Scenario: Unsupported method
- **WHEN** a client sends PUT to `/<server identifier>/Netflix`
- **THEN** the response is 501

### Requirement: Origin checking
Requests SHALL be checked against the `Origin` header per app. For YouTube apps (name starting with `YouTube`) the origin SHALL be https with a host ending in one of the app's allowed suffixes, or use the `package` scheme; any other value or a missing Origin SHALL be rejected. For other apps, a missing or empty Origin SHALL be allowed, https or `package` origins SHALL end with an allowed suffix (any when none are set), and other schemes SHALL be allowed. Rejection SHALL return 403.

#### Scenario: Non-YouTube without Origin
- **WHEN** a client calls a non-YouTube app without an Origin header
- **THEN** the request is processed

#### Scenario: YouTube without Origin
- **WHEN** a client calls a YouTube app without an Origin header
- **THEN** the response is 403

#### Scenario: Origin outside allowed suffixes
- **WHEN** a client sends `Origin: https://evil.example.org` to an app registered with suffix `.netflix.com`
- **THEN** the response is 403

### Requirement: CORS preflight
OPTIONS on `/<server identifier>/<app>` SHALL return 204 with `Access-Control-Allow-Methods: GET, POST, OPTIONS`. On an instance URL it SHALL list `DELETE, OPTIONS`, and on `hide` or `dial_data` it SHALL list `POST, OPTIONS`. Responses SHALL include `Access-Control-Max-Age: 86400` and echo the request Origin in `Access-Control-Allow-Origin`.

#### Scenario: App preflight
- **WHEN** a client sends OPTIONS to an app URL with an allowed Origin
- **THEN** the response is 204 with the methods list, max age 86400, and the origin echoed

### Requirement: Launch via POST
POST on `/<server identifier>/<app>` SHALL notify the plugin of a launch with the request body as payload, the URL query string, and an additional data URL, then answer with a `Location` header of `http://<host>:<port>/<server identifier>/<app>/run`. The status SHALL be 201 when the app was not already running or was hidden, and 200 otherwise.

#### Scenario: First launch
- **WHEN** a client POSTs to an app that has no running instance
- **THEN** the response is 201 with the Location header

#### Scenario: Launch of running app
- **WHEN** a client POSTs to an app that is already running
- **THEN** the response is 200

### Requirement: Launch payload limits
A launch request body SHALL be at most 4096 bytes and printable ASCII. Oversized bodies SHALL return 413, and bodies with other characters SHALL return 400.

#### Scenario: Oversized payload
- **WHEN** a launch body is 4097 bytes
- **THEN** the response is 413

#### Scenario: Non-printable payload
- **WHEN** a launch body contains a control character
- **THEN** the response is 400

### Requirement: Launch payload encoding
The payload SHALL be URL-encoded before it is passed to the plugin, leaving `=` and `&` unencoded, except for YouTube apps where it SHALL be passed unchanged. The query string SHALL be passed unchanged.

#### Scenario: Payload with space
- **WHEN** a client launches Netflix with body `a=b c`
- **THEN** the plugin receives the payload `a=b%20c`

### Requirement: Launch failure statuses
When a launch fails because the platform reports a forbidden launch, the response SHALL be 403. When the platform reports an unauthorized launch, it SHALL be 401. Any other launch failure SHALL return 503.

#### Scenario: Launch denied
- **WHEN** the platform rejects a launch as forbidden
- **THEN** the response is 403

### Requirement: Additional data URL
Each launch SHALL carry an additional data URL of the form `http://localhost:56889/<app identifier>/dial_data`, where the app identifier is a per-app UUID persisted in `/tmp/.dial_<app>_uuid.txt`.

#### Scenario: Launch parameters
- **WHEN** a client launches an app
- **THEN** the plugin receives an additional data URL that ends in `/dial_data` and begins with `http://localhost:56889/`

### Requirement: Application state query
GET on `/<server identifier>/<app>` SHALL return 200 with content type `text/xml; charset=utf-8` and a `service` document in namespace `urn:dial-multiscreen-org:schemas:dial` with `dialVer`, `name`, `options allowStop="true"`, `state`, and an `additionalData` element. State SHALL be `running`, `hidden`, or `stopped`. A `link rel="run" href="run"` SHALL be included unless the state is stopped. A `clientDialVer` below 2.1 SHALL see hidden reported as stopped.

#### Scenario: Running app
- **WHEN** a client GETs a running app
- **THEN** the document has state `running` and a run link

#### Scenario: Old client
- **WHEN** a client with `clientDialVer=2.0` GETs a hidden app
- **THEN** the document reports state `stopped`

### Requirement: Stop via DELETE
DELETE on an app instance URL (`run` or a numeric instance) SHALL notify the plugin of a stop and return 200. It SHALL return 403 for the system app, and 404 when the app is not running or hidden, or the instance does not match.

#### Scenario: Stop running app
- **WHEN** a client sends DELETE to `/<server identifier>/Netflix/run` for a running app
- **THEN** the plugin receives a stop event and the response is 200

#### Scenario: Stop system app
- **WHEN** a client sends DELETE for the system app
- **THEN** the response is 403

#### Scenario: Stop stopped app
- **WHEN** a client sends DELETE for an app that is stopped
- **THEN** the response is 404

### Requirement: Hide via POST
POST on `/<server identifier>/<app>/<instance>/hide` SHALL return 200 when the app is running or already hidden. It SHALL return 404 when it is stopped or not found, 501 when the platform does not implement hide, and 500 on other failures. The hide event SHALL be sent to the plugin only when the cached state is `running`.

#### Scenario: Hide running app
- **WHEN** a client POSTs hide for a running app
- **THEN** the plugin receives a hide event and the response is 200

#### Scenario: Hide stopped app
- **WHEN** a client POSTs hide for a stopped app
- **THEN** the response is 404

### Requirement: Additional data upload
POST on `http://localhost:56889/<app identifier>/dial_data` SHALL store the form-encoded body as the app's additional data, replace any earlier data, and return 200. An empty body SHALL clear the stored data. Bodies of 8192 bytes or more SHALL return 413, and bodies that are not printable ASCII SHALL return 400. An unknown app identifier SHALL return 404.

#### Scenario: Store data
- **WHEN** a local client POSTs `a=1&b=2` to the dial_data URL
- **THEN** later state queries for that app include `a` and `b` in additionalData

#### Scenario: Clear data
- **WHEN** a local client POSTs an empty body
- **THEN** the app's additional data is empty

### Requirement: Additional data access restriction
Additional data upload SHALL be accepted only from the loopback address. On the external listener, a `dial_data` request from a non-loopback address SHALL return 500 and store no data.

#### Scenario: Remote upload
- **WHEN** a client at a non-loopback address POSTs to a dial_data path on the external listener
- **THEN** the response is 500 and no data is stored

### Requirement: System app power actions
A launch of the system app with query `action=sleep` SHALL report power state `STANDBY` to the notifier, and `action=togglepower` SHALL report `TOGGLE`. When `SYSTEM_SLEEP_REQUEST_KEY` is set, the query `key` SHALL equal it, otherwise the launch SHALL fail and no power state is reported. Other system app launches SHALL be forwarded to the plugin.

#### Scenario: Sleep request
- **WHEN** a client launches system with `action=sleep` and no key is configured
- **THEN** the notifier receives power state `STANDBY` and no launch event is sent

#### Scenario: Wrong key
- **WHEN** `SYSTEM_SLEEP_REQUEST_KEY` is set and the request key does not match
- **THEN** the launch fails with status 503 and no power state is reported

### Requirement: System app state
The system app SHALL always be reported as hidden, hide and resume on it SHALL succeed without notifying the plugin, and stop SHALL be refused as bad request.

#### Scenario: System app state query
- **WHEN** a client queries the system app
- **THEN** its state is `hidden`

### Requirement: Slow-client protection
The service SHALL apply a 100 ms delay to each request on the external REST and device description listeners. A request not fully read within 2 seconds SHALL have its connection closed.

#### Scenario: Stalled request
- **WHEN** a client opens a request and does not finish sending it for 2 seconds
- **THEN** the connection is closed by the server
