<pre>template &lt;typename Char = char&gt;
class LambdaOptions {
public:
	typedef Char char_type;
	typedef std::basic_string&lt;Char&gt; String;

	class <a href="FormattingConfig">FormattingConfig</a>;
	class <a href="Keyword">Keyword</a>;
	class <a href="ParseContext">ParseContext</a>;

	<a href="#lambdaoptionscharlambdaoptions-">LambdaOptions</a> ();

	template &lt;typename Func&gt;
	void <a href="#void-lambdaoptionscharaddoption-string-const--keyword-func-const--func">AddOption</a> (String const &amp; keyword, Func const &amp; func);

	template &lt;typename Func&gt;
	void <a href="#void-lambdaoptionscharaddoption-keyword-const--keyword-func-const--func">AddOption</a> (Keyword const &amp; keyword, Func const &amp; func);

	template &lt;typename StringIter&gt;
	ParseContext <a href="#parsecontext-lambdaoptionscharcreateparsecontext-stringiter-begin-stringiter-end-const">CreateParseContext</a> (StringIter begin, StringIter end) ;const;

	String <a href="#string-lambdaoptionscharhelpdescription--const">HelpDescription</a> () const;

	String <a href="#string-lambdaoptionscharhelpdescription-formattingconfig-const--config-const">HelpDescription</a> (FormattingConfig const &amp; config) const;

	void <a href="#void-lambdaoptionscharsetgrouppriority-string-const--group-int-priority">SetGroupPriority</a> (String const &amp; group, int priority);
};</pre>


----
* <h6><code>LambdaOptions&lt;Char&gt;::LambdaOptions ()</code></h6>
Creates an empty `LambdaOptions` object.


----
* <h6><code>void LambdaOptions&lt;Char&gt;::AddOption (String const &amp; keyword, Func const &amp; func)</code></h6>
Equivalent to calling `AddOption(Keyword(keyword), func)`.


----
* <h6><code>void LambdaOptions&lt;Char&gt;::AddOption (Keyword const &amp; keyword, Func const &amp; func)</code></h6>
Adds an option to the `LambdaOptions` object. When option parsing is performed, the added option will be matched if `keyword`'s name is matched and the following command-line arguments can be successfully parsed to the arguments `func` accepts. If the option is matched, `func` will be called with the parsed arguments.

  * `func` must return `void` or [`lambda_options::ParseResult`](ParseResult). If `func` returns `void`, it behaves as if `lambda_options::ParseResult::Accept` were returned.

  * Throws [`lambda_options::OptionException`](OptionException) when the option to be added conflicts with an existing option.

  * See also: [`Keyword`](Keyword)

----
* <h6><code>ParseContext LambdaOptions&lt;Char&gt;::CreateParseContext (StringIter begin, StringIter end) const</code></h6>
Creates a new [`ParseContext`](ParseContext) for parsing the arguments given by the range `[begin, end)`.


----
* <h6><code>String LambdaOptions&lt;Char&gt;::HelpDescription () const</code></h6>
Equivalent to calling `HelpDescription(FormattingConfig())`.


----
* <h6><code>String LambdaOptions&lt;Char&gt;::HelpDescription (FormattingConfig const &amp; config) const</code></h6>
Returns a formatted help description given by the options added to `LambdaOptions` and `FormattingConfig`.

  Refer to [`Keyword`](Keyword) for the members that describe an option.

  Refer to [`FormattingConfig`](FormattingConfig) to control how the description is formatted.


----
* <h6><code>void LambdaOptions&lt;Char&gt;::SetGroupPriority (String const &amp; group, int priority)</code></h6>
When determining the order that `Keyword`s are displayed through `HelpDescription`, they are grouped by their according `group` member's priority. Lower priority values are displayed before higher priority values. If a group has no priority, it is defaulted to the maximum `int` value.