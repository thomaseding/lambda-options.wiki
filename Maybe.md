```
namespace lambda_options
{
	template <typename T>
	class Maybe {
	public:
		Maybe ();

		bool HasValidObject () const;

		T & Get ();

		T & operator* ();

		T * operator-> ();
	};
}
```

* See also: [`Parse<Char, T>`](Parse)