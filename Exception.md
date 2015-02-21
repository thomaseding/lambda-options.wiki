```
namespace lambda_options
{
	class Exception : public std::exception {
	public:
		Exception (std::string const & message);

		virtual char const * what () const throw() override;
	};
}
```