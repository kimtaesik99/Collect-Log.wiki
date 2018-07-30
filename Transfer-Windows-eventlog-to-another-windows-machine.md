#These code are just simple code for windows eventlog tranfer.
#These code are will works on Windows machines.
#These code works on Windows Powershell.
#These code are sample for transfer windows application log to another machines.
#Will be change name about logs.(System, Security....)

Get-EventLog -ComputerName remote-server -LogName Application

$Import =Get-Content "c:\TOOL\hostlist.csv" | ConvertFrom-Csv 

Foreach ($user in $Import)
$after = (Get-date).date
$before = (Get-date).date.addmonths(-1)
Get-EventLog -LogName security -After $after -Before $before 

 


