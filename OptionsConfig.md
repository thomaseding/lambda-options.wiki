```
namespace lambda_options
{
	class OptionsConfig {
	public:
		OptionsConfig ()
			: keywordStyle(KeywordStyle::Default)
		{}

	public:
		KeywordStyle keywordStyle;
	};
}
```

See also: [KeywordStyle](KeywordStyle)