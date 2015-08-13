##4. 异常返回消息Reject(msgtype=3)
acceptor端出现任何异常都返回该类型的消息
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
