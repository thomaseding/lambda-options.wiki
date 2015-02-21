```
namespace lambda_options
{
	template <typename Char, typename T>
	bool Parse (ParseState<Char> & parseState, Maybe<T> & out);
}
```

Initializes the `out` `Maybe<T>` parameter to a valid `T` if and only if this function returns `true`.