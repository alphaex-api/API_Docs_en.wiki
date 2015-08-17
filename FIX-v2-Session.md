##1. Session management

####1.1 Logon(A)

Logon(A) is the first message automatically sent by client after session successfully established between server and client, format is as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field name</th>
			<th width='20%'>Req'd</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Logon(A)</th>
			<th>HeartBtInt</th>
			<td>Y</td>
			<td>Heartbeats rate; The time interval for a heartbeat message should be reset after each message is sent, that is after sending a message, no other messages is sent in a given time interval.
			</td>
		</tr>
		<tr>
			<th>ResetSeqNumFlag</th>
			<td>N</td>
			<td>Indicates whether serial number is reset or not.</td>
		</tr>
		<tr>
			<th>Username</th>
			<td>Y</td>
			<td>accessKey（Application needed on huobi）</td>
		</tr>
		<tr>
			<th>Password</th>
			<td>Y</td>
			<td>secretKey（Application needed on huobi）</td>
		</tr>
	</tbody>
</table>
####1.2 Logout(5)
If server side authenticates the request from client is illegal, a logout message will be sent to request the client to terminate the session. Or it needs to be sent to server if client request to log out. Closing Sorket connections in any other way is considered illegal behavior.

<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="2">Logout(5)</th>
			<th>Text</th>
			<td>N</td>
			<td>Specifies the logout reason by text</td>
		</tr>
		<tr>
			<th>LogoutReason</th>
			<td>N</td>
			<td>Indicates logout reason type</td>
		</tr>
	</tbody>
</table>
####1.3 HeartBeat(0)
After the session between client and server is successfully established, if either end of a FIX connection has not sent or received any data within [HeartBtInt] seconds, it will transmit a Test Request Message(1). If there is still no response, the session will be considered disconnected.
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="1">HeartBeat(0)</th>
			<th>TextReqID</th>
			<td>N</td>
			<td>HeartBeat request ID</td>
		</tr>
	</tbody>
</table>
####1.4	 Resend Request(2)
If the message gap is detected, resend request message will be called to request again if it doesn't meet the expected value.
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="1">ResendRequest(2)</th>
			<th>TextReqID</th>
			<td>N</td>
			<td>Resend Request ID</td>
		</tr>
	</tbody>
</table>