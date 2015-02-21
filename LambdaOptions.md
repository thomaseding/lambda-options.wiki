```
template <typename Char = char>
class LambdaOptions {
public:
	typedef Char char_type;
	typedef std::basic_string<Char> String;

	class FormatConfig;
	class Keyword;
	class ParseContext;

	LambdaOptions ();

	template <typename Func>
	void AddOption (String const & keyword, Func const & f);

	template <typename Func>
	void AddOption (Keyword const & keyword, Func const & f);

	void SetGroupPriority (String const & group, int priority);

	String HelpDescription () const;

	String HelpDescription (FormatConfig const & config) const;

	template <typename StringIter>
	ParseContext CreateParseContext (StringIter begin, StringIter end) const;
};
```
