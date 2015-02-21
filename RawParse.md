```
namespace lambda_options
{
	template <typename Char, typename T>
	bool RawParse (ParseState<Char> & parseState, void * rawMemory);
}
```

Equivalent to calling `RawParser()(parseState, rawMemory)`.

See also: [`RawParser`](RawParser)