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

