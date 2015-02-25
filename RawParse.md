```
namespace lambda_options
{
	template <typename Char, typename T>
	bool RawParse (ParseState<Char> & parseState, void * rawMemory);
}
```

Equivalent to calling `RawParser()(parseState, rawMemory)`.

You probably don't want to call this function directly. Instead you should call the `lambda_options::Parse` function.

* See also: [`RawParser<Char, T>`](RawParser)
* See also: [`Parse<Char, T>`](Parse)