install Chocolatey with Powershell(run with Admin rights) - 
> Set-ExecutionPolicy Bypass; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

choco install autoit.portable

execute C:\ProgramData\Chocolatey\bin\SciTE.exe

>HotKeySet("{NUMPAD1}", "HotKeyPressed")  
HotKeySet("{NUMPAD5}", "HotKeyPressed")  
HotKeySet("{NUMPAD9}", "HotKeyPressed")  
While 1  
    Sleep(500)  
WEnd  
Func HotKeyPressed()  
    Switch @HotKeyPressed  
      Case "{NUMPAD1}"  
         Send("bbb{ENTER}")  
      Case "{NUMPAD5}"  
         Send("bbb{ENTER}")  
      Case "{NUMPAD9}"  
         Send("ryan.gribble")  
    EndSwitch  
 EndFunc   ;==>HotKeyPressed   


from Menu > Tool > compile 
exe file will be available in the same folder as your saved .au3 script 
Execute the exe file and type '1' from numpad will output 'bbb'

There are some tutorials available in Menu > Help of SciTE.exe