```
template <typename Char>
class LambdaOptions<Char>::ParseContext {
public:
	ParseContext (ParseContext const &) = delete;
	void operator= (ParseContext const &) = delete;

	ParseContext (ParseContext && other);

	ParseContext & operator= (ParseContext && other);

	void Run ();

	std::vector<String> const & Args () const;
};
```


Objects of the `LambdaOptions<Char>::ParseContext` class are created by [`LambdaOptions<Char>::CreateParseContext`](LambdaOptions#lambdaoptionscharlambdaoptions-).


----
* <h6><code>void LambdaOptions&lt;Char&gt;::ParseContext::Run ()</code></h6>
Runs the parse context against the arguments given by [`Args`](#stdvectorstring-const--lambdaoptionscharparsecontextargs--const) with the options added to the `LambdaOptions<Char>` instance that created this parse context.

  This function throws a [`lambda_options::ParseFailedException`](ParseFailedException) if not successful.


----
* <h6><code>std::vector&lt;String&gt; const &amp; LambdaOptions&lt;Char&gt;::ParseContext::Args () const</code></h6>
Returns the arguments that were used to create this parse context.

  Refer to [`LambdaOptions<Char>::CreateParseContext`](LambdaOptions#parsecontext-lambdaoptionscharcreateparsecontext-stringiter-begin-stringiter-end-const).