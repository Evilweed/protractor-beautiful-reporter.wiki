Want the report as single file pdf for archiving/mailing etc?

There many ways to do that, here is one of them:

(Windows)

printreportpdf.cmd
```console
SET DIROFREPORT=c:\cireports\nightly\
SET CHROMEPATH="C:\Program Files (x86)\Google\Chrome\Application\chrome.exe"
%CHROMEPATH% --headless --disable-gpu --run-all-compositor-stages-before-draw --print-to-pdf="%DIROFREPORT%\report.pdf" "%DIROFREPORT%\report.html"
```
If you Adjust DIROFREPORT to the path where you put your html reports and adjust CHROMEPATH to the path of the chrome application on your system, this batch file would place a report.pdf beside the report.html file.
Downside: All the background colors a missing so the report looks a bit dull.

(Linux)
```
Ok you guys should be smart enough to translate the windows batch file to bash syntax or whatever shell you use
```