This is the batch file I use for compiling sourcedoc.xml into HTML for checking:
    libxslt\bin\xsltproc.exe  --novalid --nonet --xinclude c:\docbook\xsl\html\chunk.xsl %1

You need to get hold of the following (or equivalent) to run xsltproc:

 - docbook-xsl-1.76.1.zip

 - iconv-1.9.2.win32.zip

 - libxml2-2.7.7.win32.zip

 - libxslt-1.1.26.win32.zip

 - zlib-1.2.5.win32.zip

You should be able to get them from [http://sourceforge.net/projects/docbook/files/](http://sourceforge.net/projects/docbook/files/) and [ftp://xmlsoft.org/libxml2/win32/](ftp://xmlsoft.org/libxml2/win32/)

There are some instructions at [http://www.iamcal.com/docbook-to-html/](http://www.iamcal.com/docbook-to-html/) that may be useful.