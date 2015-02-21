```
namespace lambda_options
{
	template <typename Char, typename T>
	bool Parse (ParseState<Char> & parseState, Maybe<T> & out);
}
```

Initializes the `Maybe<T>` `out` parameter to a valid `T` if and only if this function returns `true`.

* See also: [`RawParse`](RawParse)
* See also: [`Maybe`](Maybe)