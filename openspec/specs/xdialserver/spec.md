# xdialserver Specification

## Overview

Behavior of the XDial server (DIAL 2.2.1) embedded by the XCast Thunder plugin: plugin service API, DIAL REST, and SSDP discovery.

## Purpose

Describes the behavior of the XDial server, the DIAL 2.2.1 server embedded by the XCast Thunder plugin: its service API for the plugin, the HTTP REST interface and SSDP discovery exposed to cast clients, and the platform behavior for app state and system actions. Reflects the current code, not intended behavior.

## Description

The XDial server lets DIAL clients discover a device over SSDP and launch, query, hide, and stop registered applications over HTTP. The XCast Thunder plugin embeds the server and drives it through a service API (activation, friendly name, application registration, application state, network standby, manufacturer and model names). The server reports client requests back to the plugin through a notifier interface. This spec records the behavior of the current code, not intended behavior, and covers the plugin boundary together with the DIAL REST and SSDP behavior exposed to cast clients.

## Requirements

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

### Requirement: Platform initialization
The platform layer SHALL be initialized once with the service main loop context, creating the application state cache and the object that routes plugin updates. A repeated initialization SHALL succeed without recreating them. Termination SHALL release both and the main loop reference.

#### Scenario: Repeated initialization
- **WHEN** the platform layer is initialized a second time without termination
- **THEN** the call succeeds and the existing cache and routing object are kept

#### Scenario: Termination
- **WHEN** the platform layer is terminated
- **THEN** the cache, the routing object, and the main loop reference are released

### Requirement: Update routing to service handlers
Plugin updates SHALL be routed to handlers registered at startup: activation to SSDP availability and the REST enable switch, friendly name, manufacturer, and model to the device description, application registrations to the REST server, and network standby to SSDP. An activation, friendly name, manufacturer, or model update with no registered handler, or without a value for the last three, SHALL fail and have no effect.

#### Scenario: Manufacturer update routed
- **WHEN** the plugin sets a manufacturer name
- **THEN** the device description handler receives the name

#### Scenario: Missing value
- **WHEN** the plugin sets a model name that is absent
- **THEN** the update fails and the model name is unchanged

### Requirement: Power state and standby notifications
A system app sleep request SHALL deliver power state `STANDBY` and a toggle request `TOGGLE` to the registered power handler, which SHALL forward it to the notifier. Power state `ON` SHALL be deliverable the same way. A network standby change SHALL be forwarded to the registered standby handler.

#### Scenario: Handler forwards to notifier
- **WHEN** the platform delivers power state `STANDBY` to the power handler
- **THEN** the notifier receives power state `STANDBY`

### Requirement: Application instance tracking
The service SHALL keep one app instance per app that is being launched or queried, findable by app name or instance identifier, exposing name, state, and instance identifier. A launch for an app with a tracked instance SHALL reuse it. An instance SHALL stop being tracked when released, and a stopped instance created only by a state query SHALL be released after the response.

#### Scenario: Instance reused
- **WHEN** a client launches an app that already has a tracked instance
- **THEN** the same instance is used and no second instance is created

#### Scenario: Stopped app queried
- **WHEN** a client queries an app that is stopped and has no launch instance
- **THEN** the instance created for the query is released after the response

### Requirement: Post-launch state check
After the plugin accepts a launch, the service SHALL schedule a one-shot check on the service main loop, after 1 ms, that reads the app state and fires the instance state-changed notification. The REST server SHALL only log that notification.

#### Scenario: State check after launch
- **WHEN** a launch is accepted
- **THEN** a state check runs on the main loop and the state-changed notification fires with the resulting state

### Requirement: Asynchronous platform operations
The platform layer SHALL support asynchronous start, stop, and state operations as one-shot 1 ms timers on the service main loop, each tracked until it runs or is cancelled and then released. Asynchronous start SHALL run only for the apps named `Netflix` and `Youtube`, and for any other name SHALL raise a warning and start nothing. Start and stop SHALL be followed by a state check.

#### Scenario: Unsupported app for asynchronous start
- **WHEN** an asynchronous start is scheduled for an app other than `Netflix` or `Youtube`
- **THEN** a warning is raised and no app is started

#### Scenario: Cancelled operation
- **WHEN** a pending asynchronous operation is cancelled
- **THEN** its timer and tracking entry are released

### Requirement: Additional data persistence
Additional data for an app SHALL be stored in a file named after the app in `/tmp/`, created with private permissions and replaced on each upload. The file SHALL be loaded when an app instance is created and SHALL be removed when the data is cleared.

#### Scenario: Reload on instance creation
- **WHEN** an app instance is created for an app that has a stored data file
- **THEN** the stored additional data is loaded into the instance

#### Scenario: Clear removes file
- **WHEN** the additional data of an app is cleared
- **THEN** the in-memory data is emptied and the stored file is deleted

### Requirement: Additional data text format
Stored additional data SHALL be written as one `<key> <value>` pair per line, each ended by CRLF. It SHALL be read back as whitespace-separated pairs of at most 255 characters each, stopping at the first pair that cannot be read.

#### Scenario: Stored form
- **WHEN** the body `a=1&b=2` is uploaded
- **THEN** the file holds the lines `a 1` and `b 2`, each ended by CRLF

#### Scenario: Round trip
- **WHEN** stored data is loaded again
- **THEN** the same keys and values are returned

### Requirement: Printable text definition
A body SHALL be treated as printable when every byte is a visible ASCII character or ASCII whitespace (space, tab, line feed, vertical tab, form feed, carriage return).

#### Scenario: Tab accepted
- **WHEN** a launch body contains a tab character and otherwise visible ASCII
- **THEN** the body is accepted as printable

### Requirement: Launch payload retention
The service SHALL keep the payload of the latest accepted launch on the app instance. Retaining it SHALL NOT trigger a relaunch; a POST to a running app is forwarded to the plugin like any launch.

#### Scenario: Second launch of running app
- **WHEN** a client POSTs to an app that is already running
- **THEN** the plugin receives another launch event and the payload is stored again

### Requirement: Client version comparison
The `clientDialVer` query value SHALL be compared with 2.1 numerically by major, minor, and bugfix. A missing or unreadable version SHALL be treated as 0.0.0.

#### Scenario: Missing version
- **WHEN** a client queries a hidden app without `clientDialVer`
- **THEN** the document reports state `stopped`

#### Scenario: Version 2.1
- **WHEN** a client queries a hidden app with `clientDialVer=2.1`
- **THEN** the document reports state `hidden`

### Requirement: Stop failure handling
When the platform cannot complete a stop, the service SHALL run forced shutdown, which only records the event, and SHALL still answer the DELETE with 200.

#### Scenario: Stop fails
- **WHEN** a client sends DELETE for a running app and the platform stop fails
- **THEN** the response is 200

### Requirement: Error response conventions
Every error response from the REST server SHALL carry the status chosen for the failure and `Connection: close`. A request that has no valid HTTP URI SHALL be answered with 500.

#### Scenario: Error response header
- **WHEN** the REST server answers 404 for an unregistered app
- **THEN** the response carries `Connection: close`

### Requirement: REST server notifications
The REST server SHALL emit `invalid-uri` when an unregistered app is requested, and `gmainloop-quit` and `rest-enable` only from the test-build control endpoint. The service SHALL log `invalid-uri` and `gmainloop-quit` without stopping its main loop, and SHALL treat `rest-enable` as an activation change with an empty friendly name.

#### Scenario: Unregistered app requested
- **WHEN** a client requests an unregistered app
- **THEN** `invalid-uri` is emitted, logged, and the response is 404

#### Scenario: Quit notification
- **WHEN** `gmainloop-quit` is emitted
- **THEN** the event is logged and the service keeps running

### Requirement: Test-build control endpoint
Only in builds with `GDIAL_BUILD_TEST`, the REST server SHALL serve `/apps/system`: PUT with `rest_enable=true` or `false` SHALL enable or disable serving, and DELETE SHALL emit `gmainloop-quit`. Both SHALL answer 200.

#### Scenario: Disable through control endpoint
- **WHEN** a test build receives PUT `/apps/system?rest_enable=false`
- **THEN** app serving is disabled and the response is 200

### Requirement: REST server resources
Registering an app other than `system` SHALL add a loopback `dial_data` handler for its identifier, and unregistering it SHALL remove the handler. Disposing the REST server SHALL remove the apps handler and every app handler and release both HTTP servers.

#### Scenario: Unregistered app handler removed
- **WHEN** an app is unregistered
- **THEN** its loopback dial_data URL no longer resolves

#### Scenario: Dispose
- **WHEN** the REST server is disposed
- **THEN** all handlers are removed and both HTTP servers are released

### Requirement: Connection tracking cleanup
Each request on the external listeners SHALL be tracked from its start until its body is read, it is aborted, or its message is destroyed, and tracking SHALL be released at that point. Entries still tracked at shutdown SHALL be cleared.

#### Scenario: Aborted request
- **WHEN** a client aborts a tracked request
- **THEN** its read timeout is cancelled and the tracking entry is removed

### Requirement: Application state cache entries
The state cache SHALL hold per app the name, instance identifier, state, error, and last-touched time. An update SHALL replace any earlier entry for the app, a query SHALL refresh the last-touched time, and entries SHALL be freed with the cache. Netflix and YouTube SHALL use replaceable cache identifiers (`DialNetflix`, `DialYoutube` by default); other apps SHALL use their name.

#### Scenario: Update replaces entry
- **WHEN** the plugin reports a second state for the same app
- **THEN** the cache holds only the newest entry

#### Scenario: Cache identifier changed
- **WHEN** the cache identifier of YouTube is set to a new value
- **THEN** later updates and queries for YouTube use the new identifier

### Requirement: Network interface lookup
The service SHALL read the IPv4 address of a named interface as dotted text, returning none when it has no address. It SHALL read the hardware address as six lowercase hexadecimal pairs separated by colons, returning none when the lookup fails.

#### Scenario: Interface without address
- **WHEN** the address of an interface without IPv4 address is requested
- **THEN** none is returned

### Requirement: Logging
The service SHALL write log lines to stderr as `[GDIAL][<thread id>] <LEVEL> [<file>:<line>] <function>: <message>`. Levels SHALL be FATAL, ERROR, WARN, INFO, VERBOSE, and TRACE, with INFO as default and FATAL and ERROR always printed. `GDIAL_LIBRARY_DEFAULT_LOG_LEVEL` SHALL set the numeric level when the service is created, and `SYNC_STDOUT` SHALL make stdout line-buffered.

#### Scenario: Level from environment
- **WHEN** `GDIAL_LIBRARY_DEFAULT_LOG_LEVEL` is `1` at service creation
- **THEN** only FATAL and ERROR lines are printed

#### Scenario: Default level
- **WHEN** the variable is unset
- **THEN** lines up to INFO are printed

## Architecture / Design

```
   DIAL client (phone/app)                          Thunder XCast plugin
          |                                                ^   |
   SSDP M-SEARCH | HTTP :56890 (dd.xml)                     |   | gdialService API
          |      | HTTP :56889 (REST)        GDialNotifier |   v (updates, queued)
          v      v                                events    |
   +-----------------------------------------------------------------+
   |  XDial server (library embedded in the plugin)                  |
   |                                                                 |
   |  [SSDP + dd.xml] [REST server] [Connection shield]              |
   |        |              |  ^                                      |
   |        |        [App instances] <--> [App registry]             |
   |        |              |                                         |
   |  [Service impl: main-loop thread, request thread, response thread]
   |                       |                                         |
   |  [Platform app layer] -> [Platform glue + App state cache]      |
   |                       |            |                            |
   |              [Device/network/log utils]   Thunder controller    |
   +-----------------------------------------------------------------+
```

- Plugin-facing service layer: the plugin calls the service API; updates are queued to a request worker thread and client events are queued to a response worker thread that calls the notifier.
- Three HTTP listeners: external DIAL REST (port 56889), device description (port 56890), and a loopback-only REST listener (port 56889) used for additional data upload.
- A separate main-loop thread runs the HTTP servers and SSDP.
- Per-application state cache fed by plugin state reports and read by client state queries.
- Application registry holding name, prefixes, allowed origin suffixes, and allow-stop flag per registered app.
- Platform glue forwards launch, stop, hide, state, and system-app actions to the plugin and, for Netflix, to the Thunder controller.

### Component to code mapping

| Component | Code |
|---|---|
| Service API (plugin-facing) | `server/gdialservice.cpp`, `server/include/gdialservice.h` |
| Service implementation and worker threads | `server/gdialservice.cpp`, `server/include/gdialserviceimpl.h` |
| Notifier and shared types | `server/include/gdialservicecommon.h` |
| Startup options | `server/gdial-options.h`, `server/gdialservice.cpp` |
| REST server | `server/gdial-rest.c`, `server/gdial-rest.h` |
| App instances and additional data | `server/gdial-app.c`, `server/include/gdial-app.h` |
| SSDP and device description | `server/gdial-ssdp.c`, `server/gdial-ssdp.h` |
| Connection shield | `server/gdial-shield.c`, `server/gdial-shield.h` |
| String and table utilities | `server/gdial-util.c`, `server/gdial-util.h` |
| Platform app layer | `server/plat/gdial-plat-app.c`, `server/include/gdial-plat-app.h` |
| Platform glue to the plugin and Thunder | `server/plat/gdial.cpp`, `server/plat/gdial.hpp`, `server/plat/gdial-os-app.h` |
| App registry | `server/plat/gdial_app_registry.c`, `server/include/gdial_app_registry.h` |
| App state cache | `server/plat/gdialappcache.cpp`, `server/plat/gdialappcache.hpp`, `server/plat/gdialobjCacheHelper.hpp` |
| Device, network, and logging utilities | `server/plat/gdial-plat-dev.c`, `server/plat/gdial-plat-util.c`, `server/include/gdialservicelogging.h` |
| Thunder module declaration | `server/plat/Module.cpp`, `server/plat/Module.h` |
| Manual test harness | `server/gdialserver_ut.cpp` |

## External Interfaces
- SSDP: search target `urn:dial-multiscreen-org:service:dial:1`, headers `BOOTID.UPNP.ORG` and optional `WAKEUP`.
- Device description: `GET /<server identifier>/dd.xml` on TCP 56890.
- DIAL REST on TCP 56889: `OPTIONS|GET|POST /<server identifier>/<app>`, `DELETE /<server identifier>/<app>/<instance>`, `POST /<server identifier>/<app>/<instance>/hide`.
- Local additional data: `POST http://localhost:56889/<app identifier>/dial_data`.
- Plugin-facing service API: activation, friendly name, application state, application registration, protocol version, network standby mode, manufacturer name, model name.
- Notifier events to the plugin: launch with parameters, launch, stop, hide, resume, state request, stopped, power state.
- Environment variables: `XDIAL_STATIC_APPS_LOCATION`, `SYSTEM_SLEEP_REQUEST_KEY`, `ENABLE_NETFLIX_STOP`, `GDIAL_LIBRARY_DEFAULT_LOG_LEVEL`, `SYNC_STDOUT`. Flag file: `/opt/enableXdialNetflixStop`.
- Persisted files: `/opt/.dial_uuid.txt`, `/tmp/.dial_<app>_uuid.txt`, `/tmp/<app>` (additional data).

### Service API (plugin calls the service)

| Call | Inputs | Output |
|---|---|---|
| `gdialService::getInstance` | notifier pointer, startup options as a list of strings, process name string | service instance, or none when startup fails |
| `gdialService::destroyInstance` | none | none |
| `ApplicationStateChanged` | app name, state, app id, error (strings) | `GDIAL_SERVICE_ERROR_NONE` (0) |
| `ActivationChanged` | activation (`"true"` or other), friendly name | `GDIAL_SERVICE_ERROR_NONE` |
| `FriendlyNameChanged` | friendly name | `GDIAL_SERVICE_ERROR_NONE` |
| `getProtocolVersion` | none | string (`2.2.1`) |
| `RegisterApplications` | `RegisterAppEntryList*` (ownership passes to the service) | `GDIAL_SERVICE_ERROR_NONE` |
| `setNetworkStandbyMode` | bool | none |
| `setManufacturerName`, `setModelName` | string | `GDIAL_SERVICE_ERROR_NONE` |

`RegisterAppEntry` fields: `Names` (string), `prefixes` (string), `cors` (string, origin suffix), `allowStop` (int).
`GDIAL_SERVICE_ERROR_CODES` values: `GDIAL_SERVICE_ERROR_NONE` (0), `GDIAL_SERVICE_ERROR_FAILED` (1).

### Notifier events (service calls the plugin)

| Event | Parameters |
|---|---|
| `onApplicationLaunchRequestWithLaunchParam` | app name, payload, query string, additional data URL |
| `onApplicationLaunchRequest` | app name, parameter |
| `onApplicationStopRequest`, `onApplicationHideRequest`, `onApplicationResumeRequest`, `onApplicationStateRequest` | app name, app id |
| `onStopped` | none |
| `updatePowerState` | power state string (`ON`, `STANDBY`, `TOGGLE`) |

### Startup options

| Option | Meaning |
|---|---|
| `-F`, `--friendly-name` | device friendly name |
| `-M`, `--model-name` | model name |
| `-R`, `--manufacturer` | manufacturer |
| `-U`, `--uuid-name` | device UUID |
| `-W`, `--wake-on-wifi-len` | wake on wifi/lan (`on` or `off`) |
| `-I`, `--network-interface` | interface to bind |
| `-A`, `--app-list` | preset list of apps to support |
| `--feature-friendlyname` | use plugin-supplied friendly name |
| `--feature-wolwake` | advertise the WAKEUP header |

### Examples

Device description request and response:

```
GET /<server identifier>/dd.xml HTTP/1.1            (port 56890)

HTTP/1.1 200 OK
Application-URL: http://192.168.1.20:56889/<server identifier>/
Content-Type: text/xml; charset=utf-8

<root xmlns="urn:schemas-upnp-org:device-1-0" ...><device><deviceType>urn:schemas-upnp-org:device:tvdevice:1</deviceType>
<friendlyName>LivingRoom</friendlyName><manufacturer>OEM</manufacturer><modelName>Device</modelName><UDN>uuid:...</UDN></device></root>
```

Launch and state query:

```
POST /<server identifier>/Netflix HTTP/1.1          (port 56889)
Origin: https://www.netflix.com
Host: 192.168.1.20:56889

v=abc

HTTP/1.1 201 Created
Location: http://192.168.1.20:56889/<server identifier>/Netflix/run

GET /<server identifier>/Netflix?clientDialVer=2.2 HTTP/1.1

HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8

<service xmlns="urn:dial-multiscreen-org:schemas:dial" dialVer="2.2.1"><name>Netflix</name><options allowStop="true"/>
<state>running</state><link rel="run" href="run"/><additionalData/></service>
```

Stop:

```
DELETE /<server identifier>/Netflix/run HTTP/1.1    ->  HTTP/1.1 200 OK
```

## Performance

| Metric | Value |
|---|---|
| Registered applications | at most 64 |
| Launch payload | at most 4096 bytes |
| Additional data | below 8192 bytes; key and value at most 255 characters each |
| Request path | at most 1023 characters; each path element at most 64 characters |
| Per-request delay on external listeners | 100 ms |
| Request read timeout on external listeners | 2 seconds |
| Startup interface wait | up to 3 attempts, 2 seconds apart |
| Shutdown drain of in-flight requests | 50 ms |
| Post-launch state check delay | 1 ms |
| Netflix Thunder state query timeout | 1000 ms |
| Netflix forced shutdown settle time | 1 second after deactivation |
| Device description generation | once per name change; the document is cached until the friendly name, manufacturer, or model changes |

No performance tests or measured results exist; see Open Queries.

## Security
- Origin checking per app, with stricter rules for YouTube apps (see Origin checking).
- Additional data upload accepted only from the loopback address (see Additional data access restriction).
- Printable ASCII validation of launch payloads and additional data.
- Optional key for system app sleep and power toggle actions via `SYSTEM_SLEEP_REQUEST_KEY`.
- Only IPv4 clients are served; a `Host` header is required.
- Slow-client protection (see Slow-client protection).
- Server and per-app identifiers are random UUIDs, so URLs cannot be guessed; they are not authentication.

### Threat model

| Threat | Mitigation | Residual risk |
|---|---|---|
| A web page launches or stops apps across origins | Per-app Origin suffix check; YouTube requires https or package origin | Non-https and non-package origins are allowed for non-YouTube apps |
| A LAN host writes additional data for an app | Upload accepted only from the loopback address on a per-app identifier | None known |
| Oversized or binary payloads | 4096-byte and 8192-byte limits, printable ASCII check, 413 and 400 responses | None known |
| Slow or stalled connections exhaust the server | 2 second read timeout and 100 ms per-request delay | Concurrent connection count is not limited |
| Remote sleep or power toggle through the system app | System app registered only when listed; optional shared key | Without `SYSTEM_SLEEP_REQUEST_KEY` any DIAL client can send the request |
| Unexpected clients, hosts, or paths | IPv4 only, `Host` required, strict path shape, 501 or 403 otherwise | None known |
| Discovery of a disabled device | No SSDP advertising and no app handler until activation | None known |
| Sensitive data in logs | Level control through `GDIAL_LIBRARY_DEFAULT_LOG_LEVEL` | Launch payloads are logged at ERROR level and the Thunder security token at INFO level, which are not filtered by the default level |
| Eavesdropping or tampering on the LAN | None | REST and SSDP are plain HTTP without authentication, as in DIAL |

No security tests exist; see Open Queries.

## Versioning & Compatibility
- Reports DIAL protocol version `2.2.1`.
- Clients with `clientDialVer` below 2.1, or without it, see hidden reported as stopped.
- Component version: the build declares version 1.0 (`GDIAL_VERSION_MAJOR` 1, `GDIAL_VERSION_MINOR` 0) and the shared library is `gdial-plat`. No further scheme or compatibility policy is declared.
- Build-time dependency compatibility: libsoup 3.0 is used when found, otherwise libsoup 2.4; gssdp 1.2 when found, otherwise gssdp 1.0.
- Interface stability: startup option names, plugin service API signatures, and the notifier interface are the compatibility surface for the embedding plugin.
- Upgrade path: the server identifier in `/opt/.dial_uuid.txt` is reused after an upgrade, so DIAL URLs stay stable. Per-app identifiers and additional data are kept in `/tmp` and are regenerated or lost at reboot. No other migration steps exist.

## Conformance Testing & Validation

The scenarios in this spec are the conformance cases. No automated tests exist; verification is manual with the interactive harness `server/gdialserver_ut.cpp` and a command-line HTTP client.

Running the harness:
1. Build and run the harness with the startup options, for example `-I <interface> -A netflix,youtube,system`.
2. Type `enable` or `disable` to report activation, `register` to register nine test apps, `restart` to recreate the service, and `q` to quit.
3. The harness logs every notifier event (launch, stop, hide, resume, state request, power state).

Interpreting results: a case passes when the HTTP status, headers, and body match the scenario and the harness logs the expected notifier event.

| Requirement group | Procedure |
|---|---|
| Startup, identifier, activation | Start the harness, confirm the log shows the listeners, restart and confirm the identifier is reused, then `enable` and `disable` while watching SSDP |
| SSDP and device description | Send an M-SEARCH for the DIAL target and `curl -i http://<ip>:56890/<id>/dd.xml`, then a POST to check the 400 |
| Registration and matching | `register`, then request each registered and one unregistered app name and compare 200 or 404 |
| Launch, state, stop, hide | `curl -i -X POST -d '<payload>' http://<ip>:56889/<id>/<app>`, then GET, POST `.../run/hide`, and DELETE `.../run`, checking statuses and notifier events |
| Origin and CORS | Repeat requests with allowed, disallowed, and missing `Origin` values and with OPTIONS |
| Payload limits | Send bodies of 4096, 4097 bytes and with control characters |
| Additional data | POST to the `additionalDataUrl` from localhost and from another host, then GET the state |
| System app | Launch `system` with `action=sleep`, with and without `SYSTEM_SLEEP_REQUEST_KEY`, and check the power state event |
| Slow client | Open a connection, send nothing for 2 seconds, and confirm it is closed |

No test results are tracked yet; see Open Queries.

## Covered Code
- server/gdial-app.c:
    - GCompareFunc_match_instance_app_name
    - GCompareFunc_match_instance_instance_id
    - gdial_app_dispose
    - gdial_plat_app_state_cb
    - gdial_app_get_property
    - gdial_app_set_property
    - gdial_app_class_init
    - gdial_app_init
    - compare_versions
    - gdial_app_new
    - gdial_app_start
    - gdial_app_hide
    - gdial_app_resume
    - gdial_app_stop
    - gdial_app_state
    - gdial_app_state_to_string
    - gdial_app_force_shutdown
    - gdial_app_get_launch_payload
    - gdial_app_set_launch_payload
    - gdial_app_get_additional_dial_data_by_key (no callers in this repository)
    - gdial_app_set_additional_dial_data
    - gdial_app_get_additional_dial_data
    - gdial_app_refresh_additional_dial_data
    - gdial_app_clear_additional_dial_data (no callers in this repository)
    - gdial_app_find_instance_by_name
    - gdial_app_find_instance_by_instance_id
    - gdial_app_write_additional_dial_data
    - gdial_app_read_additional_dial_data
    - gdial_app_remove_additional_dial_data_file
    - gdial_app_state_response_new
- server/gdial-rest.c:
    - gdial_soup_message_security_check
    - gdial_soup_message_set_http_error
    - gdial_rest_server_registered_apps_clear
    - gdial_rest_server_should_relaunch_app (no callers in this repository)
    - GCompareFunc_match_registry_app_name
    - GCompareFunc_match_registry_app_uuid
    - gdial_rest_server_find_app_registry
    - gdial_rest_server_find_app_registry_by_uuid
    - gdial_rest_server_is_allowed_youtube_origin
    - gdial_rest_server_is_allowed_origin
    - gdial_rest_server_new_additional_data_url
    - gdial_rest_app_state_changed_cb
    - gdial_rest_server_handle_OPTIONS
    - gdial_rest_server_is_bad_payload
    - gdial_rest_server_check_instance
    - gdial_rest_server_handle_POST_hide
    - gdial_rest_server_handle_DELETE
    - gdial_rest_server_handle_POST
    - gdial_rest_server_handle_GET_app
    - gdial_rest_server_handle_POST_dial_data
    - gdial_rest_http_server_system_callback
    - gdial_local_rest_http_server_callback
    - gdial_rest_http_server_apps_callback
    - gdial_rest_server_dispose
    - gdial_rest_server_get_property
    - gdial_rest_server_set_property
    - gdial_rest_server_class_init
    - gdial_rest_server_init
    - gdial_rest_server_new
    - gdial_rest_server_register_app
    - gdial_rest_server_register_app_registry
    - gdial_rest_server_unregister_all_apps
    - gdial_rest_server_is_app_registered
    - gdial_rest_server_unregister_app (no callers in this repository)
    - GET_APP_response_builder_new (no callers in this repository)
    - GET_APP_response_builder_set_option (no callers in this repository)
    - GET_APP_response_builder_set_state (no callers in this repository)
    - GET_APP_response_builder_set_installable (no callers in this repository)
    - GET_APP_response_builder_set_link_href (no callers in this repository)
    - GET_APP_response_builder_set_additionalData (no callers in this repository)
    - GET_APP_response_builder_build (no callers in this repository)
    - GET_APP_response_builder_destroy (no callers in this repository)
- server/gdial-shield.c:
    - server_request_remove_callback
    - soup_message_read_timeout_callback
    - server_request_read_callback
    - server_request_finished_callback
    - server_request_aborted_callback
    - soup_message_weak_ref_callback
    - server_request_started_callback
    - gdial_shield_init
    - gdial_shield_server
    - gdial_shield_term
- server/gdial-ssdp.c:
    - ssdp_http_server_callback
    - gdial_ssdp_networkstandbymode_handler
    - gdial_ssdp_new
    - gdial_ssdp_destroy
    - gdial_ssdp_set_available
    - gdial_ssdp_set_friendlyname
    - gdial_ssdp_set_manufacturername
    - gdial_ssdp_set_modelname
- server/gdial-util.c:
    - gdial_util_str_str_hashtable_to_string
    - gdial_util_str_str_hashtable_to_xml_string
    - gdial_util_str_str_hashtable_from_string
    - gdial_util_str_str_hashtable_merge
    - gdial_util_is_ascii_printable
    - gdial_util_str_str_hashtable_dup
    - gdial_util_str_str_hashtable_equal (no callers in this repository)
- server/gdialserver_ut.cpp:
    - signalHandler
    - main
    - gdialServiceTest::gdialServiceTest
    - gdialServiceTest::~gdialServiceTest
    - gdialServiceTest::ActivationChanged
    - gdialServiceTest::RegisterApplications
    - gdialServiceTest::onApplicationLaunchRequestWithLaunchParam
    - gdialServiceTest::onApplicationLaunchRequest
    - gdialServiceTest::onApplicationStopRequest
    - gdialServiceTest::onApplicationHideRequest
    - gdialServiceTest::onApplicationResumeRequest
    - gdialServiceTest::onApplicationStateRequest
    - gdialServiceTest::onStopped
    - gdialServiceTest::updatePowerState
- server/gdialservice.cpp:
    - signal_handler_rest_server_invalid_uri
    - signal_handler_rest_server_gmainloop_quit
    - server_activation_handler
    - server_register_application
    - server_friendlyname_handler
    - server_manufacturername_handler
    - server_modelname_handler
    - server_powerstate_handler
    - signal_handler_rest_server_rest_enable
    - gdial_http_server_throttle_callback
    - gdial_quit_thread (no callers in this repository)
    - gdialServiceImpl::start_GDialServer
    - gdialServiceImpl::stop_GDialServer
    - gdialServiceImpl::mainThread
    - gdialServiceImpl::requestHandlerThread
    - gdialServiceImpl::responseHandlerThread
    - gdialServiceImpl::getInstance
    - gdialServiceImpl::destroyInstance
    - gdialService::getInstance
    - gdialService::destroyInstance
    - gdialService::ApplicationStateChanged
    - gdialService::ActivationChanged
    - gdialService::FriendlyNameChanged
    - gdialService::getProtocolVersion
    - gdialService::RegisterApplications
    - gdialService::setNetworkStandbyMode
    - gdialService::setManufacturerName
    - gdialService::setModelName
    - gdialServiceImpl::sendRequest
    - gdialServiceImpl::notifyResponse
    - gdialServiceImpl::onApplicationLaunchRequestWithLaunchParam
    - gdialServiceImpl::onApplicationLaunchRequest
    - gdialServiceImpl::onApplicationStopRequest
    - gdialServiceImpl::onApplicationHideRequest
    - gdialServiceImpl::onApplicationResumeRequest
    - gdialServiceImpl::onApplicationStateRequest
    - gdialServiceImpl::onStopped
    - gdialServiceImpl::updatePowerState
- server/plat/gdial-plat-app.c:
    - gdial_app_state_cb_default
    - GSourceFunc_application_start_async_cb
    - GDestroyNotify_async_source_destory
    - GDialPlatAppAsyncContext_destroy
    - GSourceFunc_application_state_async_cb
    - GSourceFunc_application_stop_async_cb
    - gdail_plat_register_activation_cb
    - gdail_plat_register_friendlyname_cb
    - gdail_plat_register_registerapps_cb
    - gdail_plat_register_manufacturername_cb
    - gdail_plat_register_modelname_cb
    - gdial_plat_init
    - gdial_plat_application_start
    - gdial_plat_application_start_async (no callers in this repository)
    - gdial_plat_application_hide
    - gdial_plat_application_resume
    - gdial_plat_application_stop
    - gdial_plat_application_stop_async (no callers in this repository)
    - gdial_plat_application_state
    - gdial_plat_application_state_async
    - gdial_plat_application_set_state_cb
    - gdial_plat_application_remove_async_source (no callers in this repository)
    - gdial_plat_term
    - gdial_plat_application_state_changed
    - gdial_plat_application_activation_changed
    - gdial_plat_application_friendlyname_changed
    - gdial_plat_application_get_protocol_version
    - gdial_plat_application_register_applications
    - gdial_plat_application_update_network_standby_mode
    - gdial_plat_application_update_manufacturer_name
    - gdial_plat_application_update_model_name
    - gdial_plat_application_service_notification
- server/plat/gdial-plat-dev.c:
    - gdial_plat_dev_nwstandby_mode_change
    - gdial_plat_dev_set_power_state_on
    - gdial_plat_dev_set_power_state_off
    - gdial_plat_dev_toggle_power_state
    - gdail_plat_dev_register_nwstandbymode_cb
    - gdail_plat_dev_register_powerstate_cb
- server/plat/gdial-plat-util.c:
    - gdial_plat_util_get_iface_ipv4_addr
    - gdial_plat_util_get_iface_mac_addr
    - sync_stdout
    - gdial_plat_util_logger_init
    - gdial_plat_util_set_loglevel (no callers in this repository)
    - gdial_plat_util_log
- server/plat/gdial.cpp:
    - GDialCastObject::GDialCastObject
    - GDialCastObject::~GDialCastObject
    - GDialCastObject::applicationStateChanged
    - GDialCastObject::friendlyNameChanged
    - GDialCastObject::registerApplications
    - GDialCastObject::getProtocolVersion
    - GDialCastObject::activationChanged
    - GDialCastObject::updateNetworkStandbyMode
    - GDialCastObject::updateManufacturerName
    - GDialCastObject::updateModelName
    - GDialCastObject::launchApplication (no callers in this repository)
    - GDialCastObject::launchApplicationWithLaunchParams
    - GDialCastObject::hideApplication
    - GDialCastObject::resumeApplication
    - GDialCastObject::stopApplication
    - GDialCastObject::getApplicationState
    - GDialCastObject::setService
    - gdial_register_activation_cb
    - gdial_register_friendlyname_cb
    - gdial_register_registerapps_cb
    - gdial_register_manufacturername_cb
    - gdial_register_modelname_cb
    - gdial_init
    - gdial_term
    - parse_query
    - gdial_os_application_start
    - GetCurrentState
    - stop_netflix
    - gdial_os_application_stop
    - gdial_os_application_hide
    - gdial_os_application_resume
    - gdial_os_application_state
    - gdial_os_application_state_changed
    - gdial_os_application_activation_changed
    - gdial_os_application_friendlyname_changed
    - gdial_os_application_get_protocol_version
    - gdial_os_application_register_applications
    - gdial_os_application_update_network_standby_mode
    - gdial_os_application_update_manufacturer_name
    - gdial_os_application_update_model_name
    - gdial_os_application_service_notification
- server/plat/gdial_app_registry.c:
    - gdial_app_regstry_dispose
    - gdial_app_registry_is_allowed_origin
    - gdial_app_registry_new
- server/plat/gdialappcache.cpp:
    - GDialAppStatusCache::getAppCacheId
    - GDialAppStatusCache::setAppCacheId
    - GDialAppStatusCache::UpdateAppStatusCache
    - GDialAppStatusCache::SearchAppStatusInCache
    - GDialAppStatusCache::doIdExist
- server/plat/gdialappcache.hpp:
    - GDialAppStatusCache::GDialAppStatusCache
    - GDialAppStatusCache::~GDialAppStatusCache
    - GDialAppStatusCache::setService
- server/plat/gdialobjCacheHelper.hpp:
    - GDialObjectCacheHelper::GDialObjectCacheHelper
    - GDialObjectCacheHelper::~GDialObjectCacheHelper
    - GDialObjectCacheHelper::findObject
    - GDialObjectCacheHelper::insert
    - GDialObjectCacheHelper::touch
    - GDialObjectCacheHelper::erase

---

## Open Queries
- The README defines XCAST_2 methods (`setEnabled`, `getEnabled`, `onApplicationLaunchRequest`, `onApplicationStopRequest`, `onApplicationStateRequest`, `onApplicationStateChanged`) that are implemented by the Thunder plugin outside this repository. Should this spec cover them, or stay at the service API boundary?
- The README lists states `running|stopped`, while the code also reports `hidden` (cached `suspended` or `hidden` maps to hidden).
- The README maps the `error` values (`none`, `forbidden`, `unavailable`, `invalid`, `internal`) to HTTP codes. The code stores the error in the state cache and does not translate it.
- The `hide` and `resume` events are not in the README. The resume event is never triggered from the REST interface.
- Stop requests are always forwarded to the plugin, regardless of cached state.
- The allow-stop flag supplied at registration is read, but the state response always contains `allowStop="true"`.
- On the external listener, a `dial_data` POST from the loopback address sets no response status in the code. The intended response is unspecified.
- Startup and deployment scripts (`server/plat/scripts/startXdial.sh`, `restartXdial_onAddressChange.sh`, `xdial.service`), including firewall rules and RFC-driven options, are not covered by this spec.
- No automated conformance tests exist; only the interactive harness in `server/gdialserver_ut.cpp`. What test strategy should this spec require?
- Method-level mapping for `server/gdial-util.c` (string and hashtable helpers) was not performed.

## References
- README.md
- docs/overview.png
- DIAL 2.2.1 specification (protocol version reported by the server)
- openspec/changes/document-xdialserver-spec (change that produced this spec)

## Change History
- [2026-12-24] - openspec - Initial as-built spec created through change `document-xdialserver-spec`.
- [2026-12-24] - openspec-templater - Restructured to match spec template.
