# Init
<p>URL: init</p>
<p>Method: Post</p>
<p>Request: device_id, push_token</p>
<p>Response:
    { 
        "result":"success/fail",
        "error_msg":"xxxxx",
    }
</p>

<p>Expected Result:
    This API will be called when application is launched. If there is nothing device registered, it will be auto-registered with push_token. Else it will just update the push_token from already registered device info.</p>

# Push Message
<p>Message body: {"action":"start/stop"}</p>
<p>Expected Result:
    Push message will be sent to the device. Once device get the push notification message, recording will be started and streamed out to the server.</p>