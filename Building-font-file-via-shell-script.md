If you don't want to install gulp and/or just downloaded pdfMake and want to use custom fonts, you can generate the `vfs_fonts.js` with an bash-script as well:

```sh
#!/bin/sh

if [ -t 1 ]; then
	target="vfs_fonts.js"
else
	target="/dev/stdout"
fi

(
	echo -n "window.pdfMake = window.pdfMake || {}; window.pdfMake.vfs = {"
	for file in "$@"; do
		file=$1
		shift
		echo -n '"'
		echo -n "$(basename $file)"
		echo -n '":"'
		echo -n "$(base64 -w 0 $file)"
		echo -n '"'
		if [ "$#" -gt 0 ]; then
			echo -n ","
		fi
	done
	echo -n "}"
) > "$target"
```