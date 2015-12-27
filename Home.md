Why did I write this library?

Initially I needed to remove comments from a JSON file that used open format for property names, and sometimes it could contain regular expressions as values:

```js
{
    textValue: 'hello', // comments
    regExValue: /pattern/ // comments
}
```
My search pointed at two libraries, none of which I found useful in the end:
* [strip-json-comments](https://github.com/sindresorhus/strip-json-comments)
* [strip-comments](https://github.com/jonschlinkert/strip-comments)

The first one can only remove comments from a simple-formatted JSON, i.e. open format for property names is out of the question, and forget any support for regular expression values. I don't even understand why bother writing such a simple-purpose library and then castrating it like this.

The second one is
