For situations where you need to search for text in one or more XML documents, but `grep`, `sed`, or `perl` isn't quite cutting it because of all the verbiage that comes with XML documents, or `xmlstarlet` isn't available on your platform, the goxpath command-line tool can be a drop-in replacement.

## Install the tool
```
go get -u github.com/ChrisTrenkamp/goxpath/cmd/goxpath
```

## List of options
```sh
$ goxpath --help
Usage of goxpath:
  -h	Suppress filename prefixes.
  -ns value
    	Namespace mappings. e.g. -ns myns=http://example.com (default map[])
  -r	Recursive
  -u	Turns off strict XML validation
  -v	Output the string value of the XPath result
```

## Usage

*example.xml*
```xml
<?xml version="1.0" encoding="UTF-8"?>
<A>
  <B>
    <C>This is some text</C>
  </B>
  <D>This is
multiline<E>text</E></D>
</A>
```

## Querying an XML file for elements
goxpath will return the XPath query on the console output, allowing you to pipe the results like you would with `grep`.
```sh
$ goxpath '/A/B/C' example.xml
<C>This is some text</C>
```

Results are separated by a newline, like `grep`.  If a result contains a newline in the text, it will be translated to `&#10;`.
```sh
$ goxpath '/A/*' example.xml
<B>&#10;      <C>This is some text</C>&#10;    </B>
<D>This is&#10;multiline<E>text</E></D>
```

## Querying XML from stdin
If no file is specified, the XML will be read from stdin.
```sh
$ cat example.xml | goxpath '/A/B/C'
<C>This is some text</C>
```

## Querying an XML file for string-values
Adding the `-v` parameter will convert XPath results into their string value.  The string value of a set of XML nodes will return the text of the first element.  Notice that the newlines are not translated to `&#10;` this time.
```sh
$ goxpath -v '/A/*' example.xml

      This is some text

```

## Querying multiple files and recurse into directories
*example2.xml*
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Z>
	<Y>Some more XML.</Y>
</Z>
```

You can specify multiple XML files, and the output will be prepended with the filename.
```sh
$ goxpath '/foo | /A' example.xml example2.xml
example.xml:<A>&#10;    <B>&#10;      <C>This is some text</C>&#10;    </B>&#10;    <D>This is&#10;multiline<E>text</E></D>&#10;</A>
example2.xml:<foo>&#10;    <bar></bar>&#10;    <spam></spam>&#10;</foo>
```

If `-r` is specified, goxpath will recurse into all directories and parse all files.  Also notice that when `-v` is used, newlines are not translated to `&#10;`.  This means that a single result can be split into multiple lines.
```sh
$ ls xml/
example2.xml  example.xml

$ goxpath -r -v '/*' xml/
xml/example.xml:
xml/example.xml:    
xml/example.xml:      This is some text
xml/example.xml:    
xml/example.xml:    This is
xml/example.xml:multilinetext
xml/example.xml:
xml/example2.xml:
xml/example2.xml:	Some more XML.
xml/example2.xml:
```

Using `-h` will suppress the file names.
```sh
$ goxpath -h -r -v '/*' xml/


      This is some text

    This is
multilinetext


	Some more XML.
```

## Creating namespace mappings

*ns.xml*
```xml
<?xml version="1.0"?>
<A xmlns="http://example.com">
	<B>This is some text.</B>
</A>
```

Namespaces mappings can be created with the `-ns` option.  You can also simply use the wildcard flag if namespaces don't matter.
```sh
$ goxpath '//B' ns.xml

$ goxpath '//*:B' ns.xml
<B xmlns="http://example.com">This is some text.</B>

$ goxpath -ns example=http://example.com '//example:B' ns.xml
<B xmlns="http://example.com">This is some text.</B>
```

## Creating variable mappings

Variables can be declared with the `-var` option.

```sh
$ goxpath -var myvar='This is some text' '/A/B/C = $myvar' example.xml
true
```

## Turning off strict validation

*dtd.xml*
```xml
<?xml version="1.0"?>
<!DOCTYPE catalog PUBLIC "-//OASIS//DTD Entity Resolution XML Catalog V1.0//EN" "catalog.dtd">
<root>
  &nsdecl;
</root>
```

If goxpath cannot parse an XML document, try turning off strict validation with the `-u` flag.
```sh
$ goxpath '/root' dtd.xml
dtd.xml: XML syntax error on line 4: invalid character entity &nsdecl;

$ goxpath -u '/root' dtd.xml
<root>&#10;  &amp;nsdecl;&#10;</root>
```
