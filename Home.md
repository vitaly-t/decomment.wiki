### Why did I write this library?

Initially I needed to remove comments from a JSON file that used open-format for property names, and sometimes it could contain regular expressions as values:

```js
{
    textValue: 'hello', // comments
    regExValue: /pattern/ // comments
}
```
My search pointed at two libraries, none of which I found useful in the end:
* [strip-json-comments](https://github.com/sindresorhus/strip-json-comments)
* [strip-comments](https://github.com/jonschlinkert/strip-comments)

The first one can only remove comments from a simple-formatted JSON, i.e. open-format for property names is out of the question, and forget any support for regular expression values. I don't even understand why bother writing such a simple-purpose library and then limiting it like this, that's just lazy.

The second one revealed many implementation issues. It relies on regular expressions to do the processing, which is slow and resource consuming, but ok, I could deal with that. What I couldn't deal with - how many bugs its has, and most importantly it doesn't even have any provision for supporting `'`, `"` and \` inside regular expressions, effectively breaking those whenever encountered.

And if any such library doesn't come with 100% code coverage, it deserves to be thrown away.

So there I was, writing this simple library that would work in all cases, to be fast and without issues. I have provided 100% coverage and every test I could think of from the very beginning. And if I missed something - please let me know.
