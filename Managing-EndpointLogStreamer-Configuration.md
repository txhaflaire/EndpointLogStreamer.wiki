## EndpointLogStreamer Configuration

This document describes the keys and values used in the EndpointLogStreamer configuration plist.

### Keys

#### logPaths

- Type: Array
- Description: An array of log file paths.

#### httpForwarderEnabled

- Type: Boolean
- Description: Indicates whether the HTTP forwarder is enabled.

#### httpConfiguration

- Type: Dictionary
- Description: Configuration for HTTP forwarding.

  ##### httpAuthorizationHeader

  - Type: String
  - Description: Authorization header for HTTP requests.

  ##### httpURL

  - Type: String
  - Description: URL for sending HTTP requests.

#### httpForwarderEnabled

- Type: Boolean
- Description: Indicates whether the HTTP forwarder is enabled.

#### sentinelForwarderEnabled

- Type: Boolean
- Description: Indicates whether the Sentinel forwarder is enabled.

#### sentinelConfiguration

- Type: Dictionary
- Description: Configuration for the Sentinel forwarder.

  ##### customerID

  - Type: String
  - Description: Customer ID / Workspace ID for Sentinel or Log Analytics integration.

  ##### sharedKey

  - Type: String
  - Description: Shared key for authentication with Sentinel.

  ##### logType

  - Type: String
  - Description: Type of logs for Sentinel.

## Example Configuration

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>httpConfiguration</key>
	<dict>
		<key>httpAuthorizationHeader</key>
		<string>Splunk 4dc134qa3-a591-252d2-be48-21553426df1</string>
		<key>httpURL</key>
		<string>https://splunk.server.com:8088/services/collector/raw</string>
	</dict>
	<key>httpForwarderEnabled</key>
	<true/>
	<key>logPaths</key>
	<array>
		<string>/var/log/install.log</string>
		<string>/var/log/jamf.log</string>
	</array>
	<key>sentinelConfiguration</key>
	<dict>
		<key>customerID</key>
		<string>18k6cc7d-yq72-4ja4-9729-1935aaf610ac</string>
		<key>logType</key>
		<string>EndpointLogs</string>
		<key>sharedKey</key>
		<string>EqnMCcDF2l7+QtrkAybpBSeWJ9SI432pboImI3zp+u5vM4CA8a3/cOFMhD+TF8xTHHD3b4A==</string>
	</dict>
	<key>sentinelForwarderEnabled</key>
	<true/>
</dict>
</plist>