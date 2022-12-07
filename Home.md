
On Fedora 37, sdcc was named sdcc-sdcc. To fix, I created `~/bin/sdcc` with
> #!/bin/bash
>
> sdcc-sdcc $@

