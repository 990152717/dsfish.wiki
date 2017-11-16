
<form action="http://192.168.1.20:8090/HotSwap?channel=CS" method="post" enctype="multipart/form-data">
	<select name="channel">
	<option value="GS">GameServer</option> 
	<option value="CS">CenterServer</option> 
	<option value="FS">FightServer</option> 
	<option value="ALL">All</option> 
	</select>
	<br><br>
	<input type="file" name="fileName"/><br><br>
	<button>Upload</button>
</form>