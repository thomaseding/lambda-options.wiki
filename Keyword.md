```
namespace lambda_options
{
	template <typename Char>
	class Keyword {
	public:
		Keyword ();
		explicit Keyword (String const & name1);
		Keyword (String const & name1, String const & name2);
		Keyword (String const & name1, String const & name2, String const & name3);
		Keyword (String const & name1, String const & name2, String const & name3, String const & name4);

		bool NamesCollide (Keyword const & other) const;

	public:
		std::vector<String> names;
		std::vector<String> exactNames;
		String desc;
		String args;
		String group;
	};
}
```
