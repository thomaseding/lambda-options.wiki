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