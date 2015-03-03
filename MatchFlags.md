```
namespace lambda_options
{
	enum class MatchFlags : size_t {
		Empty              = 0,
		IgnoreAsciiCase    = 1 << 0,
		RelaxedDashes      = 1 << 1,
		RelaxedUnderscores = 1 << 2,

		Default = Empty
	};

	MatchFlags operator& (MatchFlags a, MatchFlags b);
	MatchFlags operator| (MatchFlags a, MatchFlags b);
}
```

See also: [`OptionsConfig`](OptionsConfig)