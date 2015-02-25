```
namespace lambda_options
{
	template <typename Char>
	class Keyword {
	public:
		Keyword ();
		explicit Keyword (String const & name1);
		Keyword (String const & name1, String const & name2);

		bool NamesCollide (Keyword const & other) const;

	public:
		std::vector<String> names;      // Subject to KeywordStyle
		std::vector<String> exactNames; // Not subject to KeywordStyle
		String desc;                    // For Options<Char>::HelpDescription
		String args;                    // For Options<Char>::HelpDescription
		String group;                   // For Options<Char>::HelpDescription
	};
}
```

* See also: [`KeywordStyle`](KeywordStyle)
* See also: [`Options<Char>::HelpDescription`](Options#string-optionscharhelpdescription--const)
