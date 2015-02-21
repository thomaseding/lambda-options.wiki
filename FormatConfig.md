```
template <typename Char>
class LambdaOptions<Char>::FormatConfig {
public:
	FormatConfig ();

public:
	size_t maxWidth;
	std::vector<String> groupFilter;
};
```
