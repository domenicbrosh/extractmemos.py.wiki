I wrote this script to allow me to create local backups of my memos created with the default Memo app _without_ having to use the cloud or email.

A note created in the default Memo app and shared to a PC via Bluetooth yields a zipped archive with a .memo extension. Changing the file extension to .zip will allow the archive to be decompressed using most zip utilities. However, this can be a chore when multiple files need to be extracted. This script makes this job simple and **no root access is required**:

<img src="https://github.com/domenicbrosh/extractmemos.py/blob/master/img/memo.png" width="60"> 

**Write any note using the Memo app**

<img src="https://github.com/domenicbrosh/extractmemos.py/blob/master/img/memo1.png" width="250">

**Share the memo via Bluetooth**

<img src="https://github.com/domenicbrosh/extractmemos.py/blob/master/img/memo2.png" width="250">

**Run the script and add the path to a single memo file as an argument**

`yourCommandPrompt$ python /Users/userName/someFolder/extractMemos.py /Users/userName/someFolder/my-note.memo`

`Mary had a little lamb`

`yourCommandPrompt$`

**You may want to enter the _path of a directory_ containing multiple memo files**

`yourCommandPrompt$ python /Users/userName/someFolder/extractMemos.py /Users/userName/someFolder`

`Mary had a little lamb`

`########## END OF MEMO ##########`

`It's mother's day tomorrow... Call your mommy!`

`########## END OF MEMO ##########`

`yourCommandPrompt$`

Note that this creates one contiguous output containing all of the extracted notes with a message appended to the end of each memo listed.

**Alternatively, the output may be written to a file by using I/O redirection**

`yourCommandPrompt$ python /Users/userName/someFolder/extractMemos.py /Users/userName/someFolder/my-note.memo > memo.txt`

`yourCommandPrompt$`

