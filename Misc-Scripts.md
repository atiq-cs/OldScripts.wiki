### Expand-Archive
Deprecated by `Expand-Archive` (in PS 5.1 or higher).

`unzip.ps1` with ref, [howtogeek](http://www.howtogeek.com/tips/how-to-extract-zip-files-using-powershell)

```powershell
function Expand-ZIPFile($file, $destination)
{
    $shell = new-object -com shell.application
    $zip = $shell.NameSpace($file)

    foreach($item in $zip.items())
    {
        $shell.Namespace($destination).copyhere($item)
    }
}

Expand-ZIPFile "D:\Soft\Drivers.zip" "D:\Soft\Drivers"
```


**Set-VSEnvironment.ps1**  
Created 2011 Jun

```powershell
pushd
cd "C:\ProgData\Microsoft Visual Studio 10.0\Common7\Tools"
.\vsvars32.bat
popd
```
