```
namespace lambda_options
{
	template <typename Char, typename T>
	struct RawParser {
	public:
		bool operator() (ParseState<Char> & parseState, void * rawMemory);
	};
}
```

Specialize this class if you want to support parsing of a custom type. If this class is not specialized for your custom type, you will get a compile-time error if the lambda-options code tries to parse it.

----
* <h6><code>bool lambda_options::RawParser&lt;Char, T&gt;::operator() (ParseState&lt;Char&gt; &amp; parseState, void * rawMemory)</code></h6>
Placement-new constructs an object `T` into `rawMemory` if and only if this function returns `true`.
  * See also: [`ParseState`](ParseState).