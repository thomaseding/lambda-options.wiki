```
namespace lambda_options
{
	template <typename Char>
	class Keyword::<Char> {
	public:
		Keyword ();
		explicit Keyword (Char shortName);
		explicit Keyword (String const & longName);
		Keyword (String const & longName, Char shortName);

		bool NamesCollide (Keyword const & other) const;

	public:
		std::vector<String> names;
		String desc;
		String args;
		String group;
	};
}
```
