##4. Exception [Reject(msgtype=3)]
Acceptor echoes back message when exception occurs.
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th width="15%">Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="2">Reject(msgtype=3)</th>
			<th>RefSeqNum</th>
			<td>Y</td>
			<td>Number of sending message in quickfix framework, automatically generated.</td>
		</tr>
		<tr>
			<th>Text</th>
			<td>Y</td>
			<td>Exception text</td>
		</tr>
	</tbody>
</table>
