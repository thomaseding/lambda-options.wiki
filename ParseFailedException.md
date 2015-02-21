```
namespace lambda_options
{
	class ParseFailedException : public Exception {
	public:
		ParseFailedException (size_t beginIndex, size_t endIndex);

		virtual char const * what () const throw() override;

	public:
		size_t beginIndex;
		size_t endIndex;
	};
}
```

* See also: [`Exception`](Exception).