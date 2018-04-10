https://checkmarx.atlassian.net/wiki/spaces/KC/pages/126463827/Setting+Up+the+CxSAST+Visual+Studio+Plugin+v8.4.1+and+up

If your icons in VS are removed you have to delete your temporary icon file and let VS rebuild it.
That file is located here:
```
%LocalAppData%\Microsoft\VisualStudio\15.0_[UniqueID]\ImageLibrary
```