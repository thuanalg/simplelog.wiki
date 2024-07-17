<html>
	<body>
	<h2>3. APIs manual
	</h2>	
	<table>
		<tr>
			<th>Index</th>
			<th>Name</th>
			<th>Description</th>
			<th>Thread-safe</th>
		</tr>
		<tr>
			<td>1</td>
			<td>int	<i style="color:brown;">spl_init_log</i>( char *<i style="color:gray;">pathcfg</i>)</td>
			<td>
				<ol>
					<li><i style="color:gray;">pathcfg</i>: The path to configuring file.<br/><br/><image src="image/config.png"></image>
					</li>
				</ol>
			</td>
			<td style="color:green;">Yes</td>
		</tr>		
		<tr>
			<td>2</td>
			<td><i style="color:brown;">spllog</i>(<i style="color:gray;">level</i>, <i style="color:gray;">fmt</i>, ...)</td>
			<td>
				Level is:<br/>
				<ol style="color:green;">
					<li>SPL_LOG_DEBUG	</li>
					<li>SPL_LOG_INFO	</li>
					<li>SPL_LOG_WARNING	</li>
					<li>SPL_LOG_ERROR	</li>
					<li>SPL_LOG_FATAL	</li>
					
				</ol>
			</td>
			<td style="color:green;">Yes</td>
		</tr>		
		<tr>
			<td>3</td>
			<td>int <i style="color:brown;">spl_finish_log</i>()</td>
			<td>
				Finish log.
			</td>
			<td style="color:green;">Yes</td>
		</tr>		
	</table>
	</body>
</html>