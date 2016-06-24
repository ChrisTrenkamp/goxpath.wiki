First install goxpath:
~~~
go get -u github.com/ChrisTrenkamp/goxpath
~~~

## Hello World

In order to use goxpath, you need an XPath expression and you need to parse an XML file into a tree.  A default XML parser is supplied in the `github.com/ChrisTrenkamp/goxpath/tree/xmltree` package.  

After parsing the XPath expression and XML file, run the `Exec` function to get the result.  `Exec` will return an interface with a single function, `String()`.

*example.go*
```go
package main

import (
	"bytes"
	"encoding/xml"
	"fmt"

	"github.com/ChrisTrenkamp/goxpath"
	"github.com/ChrisTrenkamp/goxpath/tree/xmltree"
)

var xmlStr = xml.Header + `
<root>
  <text>This is some text.</text>
</root>
`

var xpExec = goxpath.MustParse(`/root/text`)

func main() {
	xTree, err := xmltree.ParseXML(bytes.NewBufferString(xmlStr))
	if err != nil {
		panic(err)
	}

	res, err := xpExec.Exec(xTree)
	if err != nil {
		panic(err)
	}

	fmt.Println(res)
}

```

*output*
```sh
$ go run example.go
This is some text.
```

## Numeric results

Run `ExecNum` to get an integer result from an XPath expression.  If the result is not an integer, goxpath will attempt to convert the result to an integer, or return an error if it can't.

```go
package main

import (
	"bytes"
	"encoding/xml"
	"fmt"

	"github.com/ChrisTrenkamp/goxpath"
	"github.com/ChrisTrenkamp/goxpath/tree/xmltree"
)

var xmlStr = xml.Header + `
<root>
  <number>20</number>
</root>
`

var xpExec = goxpath.MustParse(`/root/number * 5`)

func main() {
	xTree, err := xmltree.ParseXML(bytes.NewBufferString(xmlStr))
	if err != nil {
		panic(err)
	}

	res, err := xpExec.ExecNum(xTree)
	if err != nil {
		panic(err)
	}

	fmt.Println(res)
}
```

```sh
$ go run example.go
100
```

## Boolean results

Run `ExecBool` to get a boolean result.  If the result is not a boolean, goxpath will attempt to convert the result to a boolean, or return an error if it can't.

```go
package main

import (
	"bytes"
	"encoding/xml"
	"fmt"

	"github.com/ChrisTrenkamp/goxpath"
	"github.com/ChrisTrenkamp/goxpath/tree/xmltree"
)

var xmlStr = xml.Header + `
<root>
  <number>20</number>
</root>
`

var xpExec = goxpath.MustParse(`/root/number = 20`)

func main() {
	xTree, err := xmltree.ParseXML(bytes.NewBufferString(xmlStr))
	if err != nil {
		panic(err)
	}

	res, err := xpExec.ExecBool(xTree)
	if err != nil {
		panic(err)
	}

	fmt.Println(res)
}
```

```sh
$ go run example.go
true
```

## Mapping namespaces

To map namespaces, pass in a `func(o *goxpath.Opts)` function to the `Exec` function to specify the namespace mappings.  

```go
package main

import (
	"bytes"
	"encoding/xml"
	"fmt"

	"github.com/ChrisTrenkamp/goxpath"
	"github.com/ChrisTrenkamp/goxpath/tree/xmltree"
)

var xmlStr = xml.Header + `
<root>
  <ns xmlns="http://example.com">Namespace element.</ns>
</root>
`

var xpExec = goxpath.MustParse(`/root/example:ns`)

func main() {
	xTree, err := xmltree.ParseXML(bytes.NewBufferString(xmlStr))
	if err != nil {
		panic(err)
	}

	res, err := xpExec.Exec(xTree, func(o *goxpath.Opts) {
		o.NS["example"] = "http://example.com"
	})
	if err != nil {
		panic(err)
	}

	fmt.Println(res)
}
```

```sh
$ go run example.go
Namespace element.
```

## Node-set results

Run `ExecNode` to get the results as a node-set.  `ExecNode` will return an array of `Node`s that were found.  `Node`s are an interface for all types in an XML document, and `Elem`s are an interface for XML elements.  `goxpath.Marshal` marshals `Node`s back to XML.

```go
package main

import (
	"bytes"
	"encoding/xml"
	"fmt"
	"os"

	"github.com/ChrisTrenkamp/goxpath"
	"github.com/ChrisTrenkamp/goxpath/tree"
	"github.com/ChrisTrenkamp/goxpath/tree/xmltree"
)

var xmlStr = xml.Header + `
<root>
  <text type='text'>This is some text.</text>
  <number type='number' base='10'>20</number>
  <ns xmlns="http://example.com">Namespace element.</ns>
</root>
`

var xpExec = goxpath.MustParse(`/root/*`)

func main() {
	xTree, err := xmltree.ParseXML(bytes.NewBufferString(xmlStr))
	if err != nil {
		panic(err)
	}

	res, err := xpExec.ExecNode(xTree)
	if err != nil {
		panic(err)
	}

	for _, i := range res {
		if elem, ok := i.(tree.Elem); ok {
			fmt.Print("XML: ")
			goxpath.Marshal(elem, os.Stdout)
			fmt.Println()
			fmt.Println("String value:", elem.ResValue())

			for _, attr := range elem.GetAttrs() {
				fmt.Println("Attr:", attr.GetToken())
			}

			fmt.Println()
		}
	}
}
```

```sh
$ go run example.go
XML: <text type="text">This is some text.</text>
String value: This is some text.
Attr: {{ type} text}

XML: <number type="number" base="10">20</number>
String value: 20
Attr: {{ type} number}
Attr: {{ base} 10}

XML: <ns xmlns="http://example.com">Namespace element.</ns>
String value: Namespace element.
```

## Registering variables

Variables can be declared from XPath results and passed into other XPath expressions.  Create the mapping by passing in the variable name to the `Opts.Vars` field.

```go
package main

import (
	"bytes"
	"encoding/xml"
	"fmt"

	"github.com/ChrisTrenkamp/goxpath"
	"github.com/ChrisTrenkamp/goxpath/tree/xmltree"
)

var xmlStr1 = xml.Header + `
<root>
  <number>20</number>
</root>
`

var xmlStr2 = xml.Header + `
<root>
	<num1>3</num1>
	<num2>5</num2>
	<num3>17</num3>
</root>
`

func main() {
	xTree1 := xmltree.MustParseXML(bytes.NewBufferString(xmlStr1))
	xTree2 := xmltree.MustParseXML(bytes.NewBufferString(xmlStr2))
	num := goxpath.MustParse(`/root/*`).MustExec(xTree1)

	xp := goxpath.MustParse(`/root/*[$dividend div 4 = .]`)
	res, err := xp.ExecNode(xTree2, func(o *goxpath.Opts) {
		o.Vars["dividend"] = num
	})
	if err != nil {
		panic(err)
	}

	fmt.Println(res)
}
```

```sh
$ go run example.go
5
```

## Registering custom functions

Custom functions can be registered with goxpath.  You can return any data type that satisfies the `tree.Result` interface (which is the `String() string` function), but it's strongly recommended to satisfy the `tree.IsBool` and `tree.IsNum` interfaces as well, or predicates and numeric comparisons will not work.  Custom functions must be of the `tree.Fn` type and registered with the `Opts.Funcs` field.

```go
package main

import (
	"bytes"
	"encoding/xml"
	"fmt"
	"time"

	"github.com/ChrisTrenkamp/goxpath"
	"github.com/ChrisTrenkamp/goxpath/tree"
	"github.com/ChrisTrenkamp/goxpath/tree/xmltree"
)

var xmlStr = xml.Header + `
<root>
  <date format='02 Jan 06 15:04 MST'>27 Jul 12 13:30 EST</date>
</root>
`

type xpathDate struct {
	time.Time
}

func (d xpathDate) Bool() tree.Bool {
	return tree.Bool(d.Unix() != 0)
}

func (d xpathDate) Num() tree.Num {
	return tree.Num(d.Unix())
}

func dateFunc(c tree.Ctx, args ...tree.Result) (tree.Result, error) {
	format := time.RFC822
	dateVal := args[0].String()

	if nodeset, ok := args[0].(tree.NodeSet); ok && len(nodeset) > 0 {
		if elem, ok := nodeset[0].(tree.Elem); ok {
			if formAttr := tree.GetAttrValOrEmpty(elem, "format", ""); formAttr != "" {
				format = formAttr
			}
		}
	}

	t, err := time.Parse(format, dateVal)
	return xpathDate{Time: t}, err
}

var xpExec = goxpath.MustParse(`example:date(/root/date)`)

func main() {
	xTree, err := xmltree.ParseXML(bytes.NewBufferString(xmlStr))
	if err != nil {
		panic(err)
	}

	res, err := xpExec.ExecNum(xTree, func(o *goxpath.Opts) {
		o.NS["example"] = "http://example.com"
		o.Funcs[xml.Name{Space: o.NS["example"], Local: "date"}] = tree.Wrap{Fn: dateFunc, NArgs: 1}
	})
	if err != nil {
		panic(err)
	}

	fmt.Println(int(res))
}
```

```sh
$ go run example.go
1343413800
```
