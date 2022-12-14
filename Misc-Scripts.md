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
