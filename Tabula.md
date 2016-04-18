> :construction: **UNDER CONSTRUCTION!** This is a new page. As such, it is under construction.

> :info: This page is part of a series on [Data Science](Data Science).

According to its website, "**Tabula** is a tool for liberating data tables locked in PDF files."  What this really means is that it allows you a means to extract table data that is in a PDF and export it to a CSV file that can be put into a Microsoft Excel or [Open Office](Open Office) Calc spreadsheet.  Tabula is written in [Ruby](Ruby), though it does use some [Java](Java) stuff that requires [JRuby](JRuby).  From the `build.xml` file that is the `tabula` directory, it looks like we'll need [Apache Ant](Apache Ant).

## Installation

```
$ cd ~/Software
$ curl -SLO https://github.com/tabulapdf/tabula/releases/download/v1.0.1/tabula-jar-1.0.1.zip
$ unzip tabula-jar-1.0.1.zip
$ sudo mv tabula /opt/
$ cd /opt/tabula
$ java -Dfile.encoding=utf-8 -Xms256M -Xmx1024M -jar tabula.jar
```

In [Chromium](Chromium), open https://127.0.0.1:8080/ or use another computer to access Tabula at port 8080.

Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to close Tabula.

```
gem install bundler
gem install tabula-extractor
bundle install
```

## Usage

Tabula uses [Java](Java) and requires the use of a graphical browser.  [Chromium](Chromium) should work and should be able to read PDFs like Chrome.

You will be able to use Tabula at http://127.0.0.1:8080/

## See Also

* [Chromium](Chromium)
* [R (language)](R (language))
* [Open Office](Open Office)
* [Java](Java)
* [Ruby](Ruby)
* [JRuby](JRuby)
* [Apache Ant](Apache Ant)
* [Apache Maven](Apache Maven)

## Links

* http://tabula.technology/
* https://github.com/tabulapdf/tabula/
