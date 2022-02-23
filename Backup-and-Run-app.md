### Run app
create cmd batch file:<br>
`path\python manage.py runserver hostname/IP:8000`<br>
set hostname or IP of hosted server and add batch file to scheduler.<br>

***
### DB Backup
create cmd batch file:<br>
`"path_to_file\mysqldump.exe" --user=SET_USER --password=SET_PASSWORD --host=localhost --port=3306 --result-file="C:\asset\bkp1\db\dump.%date%.sql" --databases "assets"`<br>
set DB username and password and add batch file to scheduler.<br>
***
### Backup app
create cmd batch file:<br>
`set now=%DATE% `
`"C:\Program Files\7-Zip\7z.exe" a -tzip -mx=1 -mmt=on -mtc=off -ssw "D:\asset\bkp1\platform\assetm_%now%_plt.zip" "E:\django\*" `<br>
create archive with 7-Zip app, add batch file to scheduler.
