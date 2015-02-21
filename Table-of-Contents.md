# Table of Contents


<pre>class <a href="lambdaoptions">LambdaOptions</a>&lt;Char&gt;;
class LambdaOptions&lt;Char&gt;::<a href="parsecontext">ParseContext</a>;
class LambdaOptions&lt;Char&gt;::<a href="keyword">Keyword</a>;
class LambdaOptions&lt;Char&gt;::<a href="formatconfig">FormatConfig</a>;

namespace lambda_options
{
	class <a href="exception">Exception</a>;
	class <a href="iteratorexception">IteratorException</a>;
	class <a href="optionexception">OptionException</a>;
	class <a href="parsefailedexception">ParseFailedException</a>;

	enum class <a href="parseresult">ParseResult</a>;

	class <a href="argsiter">ArgsIter</a>&lt;Char&gt;;
	class <a href="parsestate">ParseState</a>&lt;Char&gt;;

	class <a href="maybe">Maybe</a>&lt;T&gt;;

	struct <a href="rawparser">RawParser</a>&lt;Char, T&gt;;
	bool <a href="rawparse">RawParse</a>&lt;Char, T&gt; (ParseState&lt;Char&gt; &amp;, void *);
	bool <a href="parse">Parse</a>&lt;Char, T&gt; (ParseState&lt;Char&gt; &amp;, Maybe&lt;T&gt; &amp;);
}</pre>