##1. Session management

####1.1 Logon(A)

Logon(A) is the first message sent by client after session successfully established between server and client, format is as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field name</th>
			<th width='20%'>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Logon(A)</th>
			<th>HeartBtInt</th>
			<td>Y</td>
			<td>Heartbeats rate; The time interval for a heartbeat message should be reset after each message is sent, that is after sending a message, no other message is sent in a given time interval.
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
			<td>accessKey（Application needed on huobi.com）</td>
		</tr>
		<tr>
			<th>Password</th>
			<td>Y</td>
			<td>secretKey（Application needed on huobi.com）</td>
		</tr>
	</tbody>
</table>
####1.2 Logout(5)
If server side authenticates the request from client is illegal, a logout message will be sent to request the client to terminate the session. Closing connections in any other way is considered abnormal behavior.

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
			<td>Specify the logout reason by text</td>
		</tr>
		<tr>
			<th>LogoutReason</th>
			<td>N</td>
			<td>Indicates logout reason type</td>
		</tr>
	</tbody>
</table>
####1.3 HeartBeat(0)
When either end of a FIX connection has not sent or received any data for [HeartBtInt] seconds, it will transmit a Heartbeat(0) message. When either end of a FIX connection has not received any data for [HeartBtInt] seconds, it will transmit a Test Request Message(1). If there is still no response, the session will be considered lost and corrective action will be initiated.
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
			<th rowspan="1">HeartBeat(0)</th>
			<th>TextReqID</th>
			<td>N</td>
			<td>HeartBeat request ID</td>
		</tr>
	</tbody>
</table>
####1.4	 ResendRequest(2)
If the message gap is detected, Resend Request will be called to request again if it is not the expected value.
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
			<th rowspan="1">ResendRequest(2)</th>
			<th>TextReqID</th>
			<td>N</td>
			<td>Resend Request ID</td>
		</tr>
	</tbody>
</table>